# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/debugfs.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/debugfs.c`
Read-only debugfs instrumentation for `pds_core`: it creates a top-level driver directory, per-device directories, identity/viftype files, and per-QCQ subtrees exposing queue, CQ, and interrupt-controller state. It depends on `struct pdsc`/`pdsc_qcq`, `debugfs_regset32`, direct MMIO reads from `info_regs`, and is invoked from lifecycle code in `main.c`/`core.c`. Risks/study notes: these views assume MMIO/register mappings are valid when read; `accum_work`, queue indices, and `done_color` are useful anchors when tracing AdminQ/NotifyQ forward progress.
