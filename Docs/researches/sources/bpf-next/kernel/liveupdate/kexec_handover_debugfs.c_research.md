# Research: sources/bpf-next/kernel/liveupdate/kexec_handover_debugfs.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/kexec_handover_debugfs.c`
- Purpose/integration: debugfs observability for incoming/outgoing KHO FDT blobs and scratch region metadata.
- Key symbols/deps: per-blob tracking via `struct fdt_debugfs`, add/remove helpers `kho_debugfs_blob_add()` / `_remove()`, incoming/outgoing directory setup `kho_in_debugfs_init()` / `kho_out_debugfs_init()`, top-level `kho_debugfs_init()`.
- Risks/study notes: debugfs failures are intentionally non-fatal for KHO functionality. Blob exposure relies on preserved physical memory staying valid for debugfs readers.
