# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_free_list.h

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_free_list.h`
- Purpose: declares the free-list object model and inline lookup/reference helpers.
- Important symbols/configuration: `struct pvr_free_list_node` tracks one allocation block; `struct pvr_free_list` holds refcount, owning device, user-provided backing object, FW object/mapping, page counts, thresholds, block list, and attached HWRTs.
- Dependencies: depends on `pvr_device`, `pvr_gem_object`, `pvr_fw_object`, `pvr_hwrt_data`, xarrays, mutexes, and UAPI create args from `pvr_drm.h`.
- Integration role: provides the contract used by ioctl code, HWRT code, and firmware callback handling. `pvr_free_list_lookup()` is per-file handle lookup; `pvr_free_list_lookup_id()` is global FW-ID lookup with `kref_get_unless_zero()` to avoid racing teardown.
- Risks: lookup comments mention “contexts” rather than freelists, suggesting copied commentary; callers must respect lifetime rules and lock requirements because mutable counters below `lock` are exposed in the struct.
- Study notes: this header is the quickest map of free-list ownership: per-file handles, per-device firmware IDs, `mem_block_list` for reconstruction, and `hwrt_list` for propagating reset/HWR state.
