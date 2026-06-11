# Research: sources/bpf-next/tools/virtio/Makefile

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/Makefile`
Builds userspace virtio/vhost tests plus a helper module target. Important configuration is the large `CFLAGS` block that points into kernel headers, `try-run`/`cc-option` compiler feature probing, and `oot-build` for unsupported out-of-tree experiments. Risks are strong dependence on in-tree layout and the explicitly unsupported “OOT” path.
