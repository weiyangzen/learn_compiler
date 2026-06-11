# Research: sources/bpf-next/kernel/module/stats.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/stats.c`
- Purpose: debugfs-backed accounting for module load sizes, failure modes, and duplicate-load waste.
- Important symbols: global atomics like `total_mod_size`, `invalid_kread_bytes`, `failed_becoming`, `failed_load_modules`; duplicate-failure list `dup_failed_modules`; helpers `mod_stat_bump_invalid()`, `mod_stat_bump_becoming()`, `try_add_failed_module()`, debugfs reader `read_file_mod_stats()`.
- Behavior: tracks cumulative sizes and failure counters, including extra costs from decompression; maintains per-module duplicate-failure counts and reasons (`FAIL_DUP_MOD_BECOMING`, `FAIL_DUP_MOD_LOAD`).
- Dependencies/integration: hooks are called from `main.c` and depend on `CONFIG_MODULE_STATS` and `mod_debugfs_root`.
- Risks/study notes: mostly diagnostic, but the comments explain the loader’s virtual-memory cost model very clearly and are valuable for understanding why duplicate suppression exists.
