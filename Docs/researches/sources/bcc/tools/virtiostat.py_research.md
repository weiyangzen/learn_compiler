# Research: sources/bcc/tools/virtiostat.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/virtiostat.py`
Purpose: accumulate per-virtqueue scatter-gather counts and byte totals for virtio devices. Important symbols: `virtio_stat_t`, `stats` hash keyed by `virtqueue *`, helper chain `__sg_next` and `count_len`, `record`, and four probe entry points for `virtqueue_add_*`; optional string filters are injected as `DRIVERFILTER` and `DEVNAMEFILTER` using a bounded `local_strcmp`. Dependencies/integration: kernel `virtio.h`, `scatterlist` traversal helpers/macros from the kernel headers, BCC kprobes, and periodic Python table dump/clear. Risks/study notes: verifier sensitivity is visible in explicit comments and the `asm volatile("" : "=r"(i)...)` workaround; field sizes (`driver[16]`, `dev[12]`, `vqname[12]`) truncate longer names, and counting by `virtqueue *` makes statistics lifetime-dependent on kernel object reuse.
