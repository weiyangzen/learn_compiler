# Research: sources/bpf-next/arch/powerpc/include/asm/fadump-internal.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/fadump-internal.h`
- Purpose: internal PowerPC firmware-assisted dump definitions; full implementation when `CONFIG_PRESERVE_FA_DUMP` is off, reduced state carrier when it is on.
- Important symbols: `FADUMP_MAX_MEM_REGS`, boot-memory sizing limit `MAX_BOOT_MEM_RATIO`, command IDs `FADUMP_REGISTER/UNREGISTER/INVALIDATE`, magic/version constants for crash headers, `fadump_str_to_u64()`, `struct fadump_crash_info_header`, `struct fadump_mrange_info`, `struct fw_dump`, `struct fadump_ops`.
- Dependencies/integration: depends on `pt_regs`, `cpumask`, `seq_file`, platform DT scanners `rtas_fadump_dt_scan()` and `opal_fadump_dt_scan()` behind `CONFIG_PPC_PSERIES` / `CONFIG_PPC_POWERNV`; `fw_dump.ops` is the platform dispatch surface.
- Risks/study notes: header versioning rules are explicit and ABI-like; appended-only growth is required. `fw_dump` contains many fixed-size arrays keyed by `FADUMP_MAX_MEM_REGS`, so region-count handling is a likely audit point.
