# Research: sources/bpf-next/arch/powerpc/kernel/security.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/security.c`
- Purpose: manages PowerPC CPU side-channel mitigation state, runtime toggles, sysfs/debugfs reporting, and text patching for speculation/L1D flush barriers.
- Important symbols: `setup_barrier_nospec()`, `setup_spectre_v2()`, `setup_stf_barrier()`, `setup_count_cache_flush()`, `setup_rfi_flush()`, `setup_entry_flush()`, `setup_uaccess_flush()` initialize mitigation families; `cpu_show_*()` export vulnerability strings; `toggle_branch_cache_flush()` and `update_branch_cache_flush()` patch branch flush sequences; many `early_param()` handlers disable specific mitigations.
- Dependencies: security feature bits (`SEC_FTR_*`), runtime instruction patching, per-CPU PACA data, debugfs, static keys, and platform capability detection.
- Integration role: this is the PowerPC architecture mitigation controller consulted during boot and by `/sys/devices/system/cpu/vulnerabilities/*` style reporting.
- Risks: behavior depends on layered inputs from firmware feature bits, CPU feature tables, and command-line overrides; runtime patching paths are delicate and architecture-specific; fallback L1D flush area allocation must be correct to avoid fatal early exceptions.
- Study notes: the code distinguishes “feature exists”, “mitigation enabled”, and “reporting string”; many mitigations are not per-task, so PRCTL reporting is intentionally limited.
