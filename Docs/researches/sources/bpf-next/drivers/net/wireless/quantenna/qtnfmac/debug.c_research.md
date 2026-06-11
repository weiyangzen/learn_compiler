# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/debug.c

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/debug.c`
This is a minimal debugfs wrapper layer that creates a per-bus directory and registers simple seqfile-backed entries. The important symbols are `qtnf_debugfs_init()`, `qtnf_debugfs_remove()`, and `qtnf_debugfs_add_entry()`, all delegating to kernel debugfs helpers and `qtnf_get_debugfs_dir()`. Integration is intentionally thin; the main limitation is no error handling/reporting around debugfs creation.
