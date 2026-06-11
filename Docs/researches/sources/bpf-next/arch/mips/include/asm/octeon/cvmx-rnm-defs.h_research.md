# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-rnm-defs.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-rnm-defs.h`
Purpose: register map for the RNM/random-number block. Important symbols: fixed CSR addresses (`CVMX_RNM_*`) and unions for `bist_status`, `ctl_status`, `eer_dbg`, `eer_key`, and `serial_num`, including model-specific layouts (`cn30xx`, `cn50xx`, `cn63xx`).

Dependencies/integration: relies on `CVMX_ADD_IO_SEG` from core CVMX headers and is consumed by code doing CSR reads/writes. Risks/study notes: fields change by model generation, especially `ctl_status`; code must choose the right view or it will misprogram entropy/RNG control bits.
