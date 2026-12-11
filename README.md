# Unknown Sample Identification Using NCBI Nucleotide Databank, FASTA & BLAST

## Overview
A beginner bioinformatics mini-project demonstrating sequence retrieval, FASTA formatting, and taxonomic identification of unknown DNA samples using NCBI's Nucleotide (`nt`) database and Standard Nucleotide BLAST (`blastn`).

## Tools & Databases Used
* **Sequence Databank:** [NCBI Nucleotide](https://www.ncbi.nlm.nih.gov/nuccore/)
* **File Format:** FASTA (`.fasta` / `.txt`)
* **Alignment Tool:** [NCBI BLASTn](https://blast.ncbi.nlm.nih.gov/Blast.cgi) (`core_nt` database, MegaBLAST algorithm)

## Workflow
1. **Sequence Retrieval:** Retrieved nucleotide sequences from the NCBI Nucleotide databank in FASTA format.
2. **Sample Anonymization:** Replaced the original organism accession headers with custom identifiers (`>Mystery_Sample_1`, etc.) to simulate unlabelled lab samples while keeping the raw nucleotide sequence intact.
3. **Sequence Alignment (`blastn`):** Queried the anonymized FASTA files against NCBI's core nucleotide database (`core_nt`).
4. **Result Evaluation:** Identified each sample by comparing **Query Cover**, **E-value**, and **Percent Identity** across top hits.

## Results Summary

| Sample ID | Predicted Organism | Top Accession Match | Query Cover | E-value | Percent Identity |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Mystery_Sample_1` | *Cupriavidus taiwanensis* | `LT984813.1` | 100% | 0.0 | 99.93% |
| `Mystery_Sample_2` | *Pending* | — | — | — | — |
| `Mystery_Sample_3` | *Pending* | — | — | — | — |

## Key Observations
* **High-Confidence Match (`Mystery_Sample_1`):** Achieved 100% query coverage, an E-value of `0.0`, and `99.93%` sequence identity with *Cupriavidus taiwanensis* isolate SWF 66322.
* **Closely Related Taxa:** Secondary alignments included closely related species within the same genus (such as *Cupriavidus mimosae* at ~99.1%–99.26% identity), highlighting why evaluating both percent identity and top-hit ranking is essential for accurate species-level identification.

## Repository Structure
```text

├── data/
│   └── Mystery_Sample_1.fasta   # Anonymized query sequence in FASTA format
└── README.md                    # Project documentation and BLAST results
