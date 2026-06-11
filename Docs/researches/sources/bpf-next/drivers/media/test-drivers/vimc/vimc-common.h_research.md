# Research: sources/bpf-next/drivers/media/test-drivers/vimc/vimc-common.h

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/vimc-common.h`
- Purpose: shared VIMC declarations: custom control IDs, frame/timing constants, allocator mode, colorimetry clamp macro, pixel-map/entity/topology structs, and cross-entity helper prototypes.
- Risks/study notes: the `vimc_colorimetry_clamp()` macro is widely reused during format negotiation and defines the project’s “invalid means DEFAULT” policy; `struct vimc_ent_device` is the key abstraction tying media entities to per-node frame processors and, for video nodes, format introspection.
