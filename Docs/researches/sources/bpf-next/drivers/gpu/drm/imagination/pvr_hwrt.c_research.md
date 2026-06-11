# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_hwrt.c

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_hwrt.c`
- Purpose: creates and tears down HWRT datasets used by render jobs, including common HWRT state, per-RT data, optional multi-render-target helpers, and free-list association.
- Important symbols/configuration: `struct pvr_rt_mtile_info`, helper encoders `get_cr_isp_mtile_size_val()`, `get_cr_multisamplectl_val()`, `get_cr_te_aa_val()`, `hwrt_init_common_fw_structure()`, `hwrt_data_init_fw_structure()`, `pvr_hwrt_dataset_create()`.
- Dependencies: depends on free lists for PM memory, FW object creation/cleanup, GPU feature queries for tile/sample layout, CR register field macros, and UAPI creation args.
- Integration role: converts userspace render-target geometry and buffer addresses into firmware-visible HWRT structures. Jobs later reference `hwrt->fw_obj`, and freelist reconstruction updates attached HWRT firmware state.
- Risks: correctness is geometry/sample-layout sensitive; the minimum free-list size check happens only on the local freelist; teardown warns on FW cleanup failure but proceeds; per-layer optional allocations must unwind cleanly.
- Study notes: separate the “common immutable render-target geometry/control block” from each `struct pvr_hwrt_data` instance. The freelist link is important because HWRT state must be reset when a freelist is reconstructed.
