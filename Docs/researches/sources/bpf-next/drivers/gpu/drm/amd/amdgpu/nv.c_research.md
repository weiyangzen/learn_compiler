# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nv.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nv.c`
- Purpose: Navi-family common ASIC glue: selects codec capability tables, defines register-access helpers, reset policy, ASPM plumbing, doorbell indices, clock/power-gating policy, and the `nv_common_ip_block` lifecycle hooks.
- Important symbols: `nv_common_ip_block`, `nv_asic_funcs`, `nv_query_video_codecs()`, `nv_common_early_init()/hw_init()/late_init()`, `nv_init_doorbell_index()`, `nv_asic_reset_method()`, `nv_common_set_clockgating_state()`, and large codec tables for Navi/Sienna Cichlid/Beige Goby/Yellow Carp including SR-IOV variants.
- Dependencies/integration: pulls in many IP headers (`nbio_v2_3`, `nbio_v7_2`, `gfx`, `sdma`, `vcn`, `jpeg`, `smuio`, `mxgpu_nv`), firmware/PCI/DRM APIs, and shared AMDGPU helpers; critically, it consumes `adev->nbio.funcs` from the versioned NBIO backends to program ASPM, doorbells, MMIO remap, and clock gating.
- Risks/study notes: feature flags and `external_rev_id` are hard-coded by exact `GC_HWIP` versions; clock-gating enablement only actively toggles NBIO/HDP/SMUIO for a narrow set of NBIO IP versions; several functions are TODO stubs (`read_disabled_bios`, UVD/VCE clock setters); SR-IOV paths override codec tables and some CG/PG behavior, so virtualization materially changes semantics.
