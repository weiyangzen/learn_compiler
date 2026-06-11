# Research: sources/bpf-next/crypto/ripemd.h

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/ripemd.h`
Purpose: shared RIPEMD constants header. Important contents: digest/block sizes plus initial state words `RMD_H0..H4` and round constants `RMD_K1..K9`. Dependencies: used by RIPEMD implementations, visibly `rmd160.c`. Integration role: centralizes algorithm constants rather than duplicating them. Risks/study notes: purely declarative; correctness is entirely in constant values.
