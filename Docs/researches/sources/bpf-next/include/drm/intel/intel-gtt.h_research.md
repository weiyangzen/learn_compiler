# Research: sources/bpf-next/include/drm/intel/intel-gtt.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/intel-gtt.h`
Public GMCH/GTT control API shared by `intel-gtt.ko` and i915: probe/remove, GTT enable/flush, single-page and SG insertion, clear/read helpers, and a few AGP-related flags. It depends on PCI/AGP/scatter-gather types and integrates at the lowest layer of aperture programming; study focus should be on lifecycle (`probe` -> `enable` -> insert/flush -> remove`) and the risk that misuse of global GTT state or flags can corrupt system-visible mappings.
