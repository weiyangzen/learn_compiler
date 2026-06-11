# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/Makefile

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/Makefile`
- Purpose: object composition for the NITROX PF module `n5pf`.
- Important symbols/config: fixed object list for main/isr/lib/hal/request/algs/mailbox/skcipher/aead, with optional `nitrox_sriov.o` and `nitrox_debugfs.o`.
- Integration/study notes: the directory is organized around device services (`hal`, `isr`, `lib`) and crypto front-ends (`skcipher`, `aead`), with SR-IOV/debugfs kept optional.
