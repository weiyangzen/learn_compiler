# Research: sources/bpf-next/drivers/crypto/nx/nx_debugfs.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx_debugfs.c`
Purpose: optional debugfs exposure of runtime NX crypto statistics. Important symbols: `nx_debugfs_init()` creates `aes_ops`, `sha256_ops`, `sha512_ops`, byte counters, and last-error fields under `debugfs/NX_NAME`; `nx_debugfs_fini()` removes the subtree. Dependencies/integration: compiled only with `CONFIG_DEBUG_FS`, called from `nx_register_algs()`/`nx_remove()` through macros in `nx.h`, and directly reads atomic counters from `struct nx_stats`. Risks/study notes: purely observational, but the files are wired to internal atomic `.counter` fields, so structure layout assumptions matter.
