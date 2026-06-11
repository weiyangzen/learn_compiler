# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_hwrt.h

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_hwrt.h`
- Purpose: declares HWRT dataset/data structures and lookup/refcount helpers.
- Important symbols/configuration: `struct pvr_hwrt_data` with FW object plus optional SRTC/RAA objects, and `struct pvr_hwrt_dataset` with common FW object, shared common data, RT data array, freelists, and `max_rts`.
- Dependencies: depends on `pvr_device`, `pvr_free_list`, `pvr_fw_object`, and FW shared ABI types.
- Integration role: jobs consume `pvr_hwrt_data`; render-context submissions hold dataset refs via lookup helpers; free lists keep a list node per HWRT for reconstruction/HWR recovery.
- Risks: `pvr_hwrt_data_lookup()` returns an element pointer while holding the dataset ref; callers must pair with `pvr_hwrt_data_put()` rather than freeing the element directly.
- Study notes: static assertions in the `.c` file fix array sizes to firmware ABI constants, so this header represents a fairly tight ABI coupling.
