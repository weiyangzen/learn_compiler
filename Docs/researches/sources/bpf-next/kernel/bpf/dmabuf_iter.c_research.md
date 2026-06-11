# Research: sources/bpf-next/kernel/bpf/dmabuf_iter.c

Source group: `group-003902-7b6d28da16f9`
Grouped report: `Docs/researches/groups/group-003902-7b6d28da16f9_research.md`

## `sources/bpf-next/kernel/bpf/dmabuf_iter.c`
- Purpose: implements a BPF iterator target over `struct dma_buf` objects and also exposes a kfunc-style iterator state object.
- Important symbols: `struct dmabuf_iter_priv`, `dmabuf_iter_seq_*`, `struct bpf_iter__dmabuf`, `bpf_dmabuf_reg_info`, `bpf_iter_dmabuf_new/next/destroy`.
- Configuration/details: iterator target name is `"dmabuf"` and advertises `BPF_ITER_RESCHED`. `dmabuf_iter_priv->dmabuf` preserves a ref across `seq_stop()`/resume boundaries.
- Dependencies: dma-buf core iteration helpers, seq_file, generic BPF iterator registration, BTF ID for `struct dma_buf`.
- Integration role: supports both seq-file based iterator programs and explicit iterator-state use from BPF via opaque `struct bpf_iter_dmabuf` / kernel-side `struct bpf_iter_dmabuf_kern`.
- Risks: `dmabuf_iter_seq_fini()` must drop a saved reference if iteration is abandoned after `stop`. `bpf_iter_dmabuf_destroy()` is required to release a live iterator-held buffer. The visible snippet defines kfuncs but does not show their BTF registration site.
- Study notes: the file is a good example of iterator state split into user-visible opaque storage and kernel-private typed storage.
