# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/cgrp.h

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/cgrp.h`
Declares the data structures and APIs for channel groups and their context layers. Important fields are `hw`, `id`, `ectxs`, `vctxs`, `mutex`, and the runlist/group relationship; it also defines RC state values and tracing macros. Integration role is the shared ownership model underneath modern FIFO scheduling. Study note: this header explains why channels can share engine contexts even when userspace does not explicitly create TSGs.
