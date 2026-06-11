# Research: sources/bpf-next/arch/riscv/errata/mips/errata.c

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/errata/mips/errata.c`
Purpose: MIPS vendor errata patcher, currently for a pause-opcode workaround on CPUs exposing `XMIPSEXECTL`.

Important symbols/configuration: `errata_probe_pause()`, `mips_errata_probe()`, `mips_errata_patch_func()`; uses `ERRATA_MIPS_P8700_PAUSE_OPCODE`, `MIPS_VENDOR_ID`, `riscv_isa_vendor_extension_available()`.

Dependencies/integration: walks `struct alt_entry` range and patches matching entries with `patch_text_nosync()` under `text_mutex`, skipping early-boot stage.

Risks: condition `if (cpu_req_errata && tmp)` looks suspiciously broad; it checks both are nonzero, not `cpu_req_errata & tmp`, so any nonzero errata set would patch every alternative entry encountered. Within visible code, that is the main correctness risk.

Study notes: this file is small enough that the alternative selection logic should be reviewed line-by-line.
