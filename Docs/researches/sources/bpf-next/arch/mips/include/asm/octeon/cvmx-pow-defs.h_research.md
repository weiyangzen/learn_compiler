# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pow-defs.h

Source group: `group-000780-0acb72838e68`
Grouped report: `Docs/researches/groups/group-000780-0acb72838e68_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pow-defs.h`
- Purpose: CSR and bitfield definitions for POW/SSO work scheduling hardware, covering BIST/ECC, QoS thresholds, per-PP group masks, work-queue interrupts, and scheduler counters/program counters.
- Important symbols: `CVMX_POW_*` plus newer `CVMX_SSO_*` macros; unions for `pow_ecc_err`, `pow_pp_grp_mskx`, `pow_qos_thrx`, `pow_wq_int*`, `pow_iq_*`, and `sso_wq_int_thrx`.
- Dependencies/integration: depends on the standard Cavium MMIO and endianness machinery; used indirectly by higher-level POW APIs and directly by code that configures scheduling groups, interrupts, or hardware thresholds.
- Risks/study notes: field widths scale with processor generation (`cn30xx` to `cn66xx`), especially for counters and thresholds; the coexistence of legacy POW and newer SSO register namespaces suggests mixed-generation support in one header, so callers must know which hardware block is actually present.
