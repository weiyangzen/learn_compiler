# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/gtt.h

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/gtt.h`
- Purpose: declares the GTT/MM abstraction used by GVT and defines the key data structures shared with `gtt.c`.
- Important symbols: `struct intel_gvt_gtt_entry`; operation tables `intel_gvt_gtt_pte_ops` and `intel_gvt_gtt_gma_ops`; enums `intel_gvt_gtt_type` and `intel_gvt_mm_type`; `struct intel_vgpu_mm` for GGTT/PPGTT instances; `struct intel_vgpu_ppgtt_spt`, `intel_vgpu_oos_page`, `intel_vgpu_gtt`, and scratch-page helpers.
- Dependencies: Linux core types, kref/mutex/radix tree, and `gt/intel_gtt.h`.
- Integration role: defines the public API for per-vGPU memory setup, GGTT emulation, PPGTT lookup/lifetime, GPA translation, and synchronization helpers used before workload execution.
- Risks: the header exposes a broad mutable surface, so lifecycle discipline matters: `intel_vgpu_mm_get/put`, `pin/unpin`, and list/radix ownership are central to correctness. The presence of out-of-sync and post-shadow machinery signals nontrivial write-tracking semantics.
- Study notes: understanding the enum taxonomy is key: “entry” types, “pt” types, root entry types, and shadow scratch-page types are all distinct and `gtt.c` uses those distinctions heavily.
