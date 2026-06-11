# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_gmch.c

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_gmch.c`
- Purpose: GGTT backend for pre-gen6 / GMCH-style platforms using the `intel-gtt` AGP/GMCH helpers instead of direct GTTMMADR programming.
- Important symbols/configuration: `gmch_ggtt_insert_page()`, `gmch_ggtt_insert_entries()`, `gmch_ggtt_clear_range()`, `gmch_ggtt_invalidate()`, `intel_ggtt_gmch_probe()`, and `intel_ggtt_gmch_enable_hw()`.
- Platform behavior: maps PAT choice onto AGP flags (`AGP_USER_MEMORY` vs `AGP_USER_CACHED_MEMORY`), and optionally enables `ggtt->do_idle_maps` for Gen5 mobile + VT-d via `needs_idle_maps()`.
- Dependencies: `intel_gmch_*` helpers from `intel-gtt`, GT/GGTT core types, PCI/device info, and VT-d detection.
- Integration role: selected by `ggtt_probe_hw()` for older platforms; it plugs the same `i915_address_space` method table used by newer direct-MMIO GGTT backends.
- Risks: the VT-d quirk is performance-impacting and indicates correctness depends on draining DMA before unmaps on affected systems.
- Study notes: this file is intentionally small because most heavy lifting is delegated to the shared `intel-gtt` layer.
