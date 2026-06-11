# Research: sources/bpf-next/include/drm/drm_ras.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_ras.h`
Purpose: DRM-side Reliability/Availability/Serviceability node registration API. Important symbols: `drm_ras_node` with node identity, error counter range, mandatory `query_error_counter` callback for counter nodes, and register/unregister APIs behind `CONFIG_DRM_RAS`. Dependencies: UAPI `drm_ras.h` for node types and userspace ABI. Integration role: drivers register RAS nodes so a common core can enumerate/query error counters, likely over netlink; risks are sparse-range handling (`-ENOENT` is special), stable naming, and keeping callback behavior ABI-friendly. Study notes: this header is small but ABI-facing because it mirrors UAPI concepts.
