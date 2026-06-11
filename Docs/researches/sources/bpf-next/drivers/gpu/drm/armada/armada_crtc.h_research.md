# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_crtc.h

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_crtc.h`
Defines Armada CRTC private state, queued-register helper macros, and the small clock-selection API contract used by variants. `struct armada_crtc` stores variant hooks/data, MMIO base, per-field timing cache, cursor state, IRQ state, pending atomic register batches, and pending flip event. Study note: the register queue macros (`armada_reg_queue_*`) explain much of the deferred programming style in `armada_crtc.c`.
