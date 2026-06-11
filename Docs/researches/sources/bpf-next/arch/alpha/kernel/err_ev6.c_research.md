# Research: sources/bpf-next/arch/alpha/kernel/err_ev6.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/err_ev6.c`
- Purpose: decodes EV6 logout frames by parsing IBOX, MBOX, and CBOX state, classifying dispositions, and printing detailed fault context when needed.
- Dependencies/integration/risk/study notes: depends on EV6 machine-check frame layout, shared dump helpers, and register-display helpers. Study note: bit decoding is all local constant logic, so this file is the main human-readable map from PAL logout bits to cache/ECC/parity diagnoses.
