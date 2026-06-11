# Research: sources/bpf-next/arch/riscv/errata/thead/errata.c

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/errata/thead/errata.c`
Purpose: T-Head vendor errata/workaround handler covering MAE, nonstandard cache management ops, PMU handling, and ghostwrite vulnerability signaling.

Important symbols/configuration: CSR `CSR_TH_SXSTATUS`, bit `SXSTATUS_MAEE`; inline-encoded nonstandard cache op instructions via `THEAD_*` macros and `THEAD_CMO_OP`; cache op callbacks `thead_errata_cache_*`; probe helpers `errata_probe_mae/cmo/pmu/ghostwrite`; main dispatcher `thead_errata_patch_func()`.

Dependencies/integration: integrates with alternatives, cache noncoherency registration, `ghostwrite_set_vulnerable()`, text patching, and early boot icache flush. Some patches are applied by raw `memcpy()` during `RISCV_ALTERNATIVES_EARLY_BOOT` because MMU/text patch helpers are unavailable.

Risks: assumes target c9xx cores report `arch_id` and `impid` as zero, so matching is coarse. Inline `.long` encodings for proprietary cache ops are opaque and correctness-critical. Early-boot self-modifying code must flush icache explicitly.

Study notes: this file mixes “patch alternatives” and “register workaround behavior” patterns; the CMO registration path is as important as the instruction patching path.
