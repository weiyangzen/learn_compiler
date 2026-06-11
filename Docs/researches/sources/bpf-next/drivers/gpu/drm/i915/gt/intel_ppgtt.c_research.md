# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ppgtt.c

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ppgtt.c`
- Purpose: allocates/frees PT/PD structures, manages PD entries, initializes PPGTT hardware state, provides generic bind/unbind logic, and preallocates/maps PT stash objects.
- Important symbols/configuration: `alloc_pt()`, `alloc_pd()`, `free_px()`, `__set_pd_entry()/clear_pd_entry()/release_pd_entry()`, `i915_ppgtt_init_hw()`, `i915_ppgtt_create()`, `ppgtt_bind_vma()/unbind_vma()`, `i915_vm_alloc_pt_stash()/map_pt_stash()/free_pt_stash()`, `ppgtt_init()`.
- Dependencies/integration: delegates gen-specific create/enable to `gen6_ppgtt` or `gen8_ppgtt`; uses GEM PT objects, scratch encodings, VM function pointers, and VMA resource metadata.
- Risks/study notes: `release_pd_entry()` is concurrent and lock-sensitive; stash allocation counts are derived from VM geometry and page size, so off-by-one mistakes would be latent and destructive. `wmb()` after inserting entries highlights ordering requirements.
