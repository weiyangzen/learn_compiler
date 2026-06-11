# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_reg.h

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_reg.h`
Large register-definition header for legacy and NV50+ hardware blocks: PFB, PFIFO, PGRAPH, display, AUX, PMC, user channels, and assorted bitfields. It contains no executable logic, but it is ABI/binary-tooling relevant because it defines the magic offsets and field masks used by low-level MMIO paths elsewhere.

Dependencies are implicit only. Integration role: shared hardware reference for older direct-register code paths, display, FIFO, and channel handling.

Study note: this is a partial import with explicit comment saying rules-ng is the fuller source of truth. When reverse-mapping a magic register access in Nouveau, this header is the first local lookup point.
