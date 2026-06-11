# Research: sources/bpf-next/arch/mips/mm/sc-debugfs.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/sc-debugfs.c`
- Purpose: debugfs control surface for MIPS L2 cache prefetch state.
- Important symbols/config: `sc_prefetch_read()` exposes `Y\n`/`N\n`; `sc_prefetch_write()` parses booleans with `kstrtobool_from_user()` and calls `bc_prefetch_enable()`/`bc_prefetch_disable()`. `sc_debugfs_init()` creates `l2cache/prefetch` under `mips_debugfs_dir` via `late_initcall`.
- Dependencies/integration: depends on `bcache` ops exposing prefetch controls and on debugfs infrastructure.
- Risks/study notes: no capability checks beyond file mode bits. Behavior is only meaningful on backends that implement prefetch hooks.
