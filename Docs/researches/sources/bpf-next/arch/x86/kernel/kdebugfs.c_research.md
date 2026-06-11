# Research: sources/bpf-next/arch/x86/kernel/kdebugfs.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kdebugfs.c`
- Purpose: creates x86-specific debugfs state, mainly raw boot parameters and boot `setup_data` inspection when `CONFIG_DEBUG_BOOT_PARAMS` is enabled.
- Key symbols/config: exported `arch_debugfs_dir`; `setup_data_read()`, `create_setup_data_nodes()`, `boot_params_kdebugfs_init()`, `arch_kdebugfs_init()` via `arch_initcall`.
- Dependencies/integration: walks `boot_params.hdr.setup_data`, handles `SETUP_INDIRECT`, uses `memremap()`/`memunmap()`, and publishes per-entry directories with `type` and `data`.
- Risks/study notes: setup-data node allocations are not individually freed on success because debugfs nodes keep the backing pointer; indirect entries with invalid nested indirect types are exposed as raw data rather than rejected.
