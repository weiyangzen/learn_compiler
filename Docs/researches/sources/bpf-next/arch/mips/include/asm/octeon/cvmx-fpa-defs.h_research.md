# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-fpa-defs.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-fpa-defs.h`
- Purpose: CSR address/bitfield definitions for the Free Pool Allocator, including pool sizes/thresholds, queue page indices, interrupt status, BIST, and control/status registers.
- Important symbols: address macros for `CVMX_FPA_CTL_STATUS`, `INT_ENB`, `INT_SUM`, `POOLX_*`, `QUEX_*`, `FPFX_*`, `WQE_THRESHOLD`, `PACKET_THRESHOLD`; unions describe control/interrupt/error fields and family-specific layouts (`cn30xx`, `cn61xx`, `cn63xx`, `cn68xx`).
- Dependencies/integration: depends on `CVMX_ADD_IO_SEG` and endianness macros; higher-level allocation code in `cvmx-fpa.h` uses these CSRs.
- Integration role: hardware register schema for pool management, diagnostics, and interrupt decoding; critical for boot-time setup and runtime health checks.
- Risks/study notes: some macros are generated from other macros with offset masking and special cases for queue/pool 8; field widths vary by family, particularly queue size/threshold and interrupt bits, so generic code must branch by chip.
