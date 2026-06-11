# Research: sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_sdc.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_sdc.c`
Models the SDRAM controller register surface, including BF561’s special 32-bit `sdbctl` handling and default SDRAM configuration (`EBE | EBSZ_64 | EBCAW_10`). It integrates as an MMR-only device attached by `reg`, not as a full external SDRAM memory mapper like AMC. The code is mostly a stub: no actual SDRAM bank attach/visibility changes occur, `SRFS`/W1C details are noted as unimplemented, and there is no default invalid-register branch in the read/write switches, so unknown offsets inside the mapped block can silently no-op.
