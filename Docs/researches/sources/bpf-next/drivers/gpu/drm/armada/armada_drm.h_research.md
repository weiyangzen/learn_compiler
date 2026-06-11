# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_drm.h

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_drm.h`
Shared Armada driver header with small helpers and core private/variant structs. `armada_updatel()` is the standard masked-write helper, `armada_pitch()` encodes the 128-byte pitch alignment policy, `struct armada_variant` abstracts per-SoC hooks, and `struct armada_private` owns global DRM/MM state and properties. Integration role is foundational across the Armada sources; study note: framebuffer sizing and property wiring depend on declarations not shown here.
