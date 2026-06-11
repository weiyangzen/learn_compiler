# Research: sources/bpf-next/drivers/hv/mshv_root_hv_call.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_root_hv_call.c`
Purpose: bulk of the Hyper-V hypercall wrapper layer for partition/VP/port/stats/memory management used by the `mshv_root` module.

Important symbols/configuration: batching constants are derived from `HV_HYP_PAGE_SIZE`. Creation/init/finalize/delete partition helpers loop on `hv_result_needs_memory()` and satisfy deposits via `hv_deposit_memory()`. GPA map/unmap logic supports 2M large pages via `HV_MAP_GPA_LARGE_PAGE` / `HV_UNMAP_GPA_LARGE_PAGE`, unmapping partial work on failure. VP state getters/setters support either PFN-backed page lists or inline byte payloads with variable-header hypercall encoding. Stats-page mapping supports both legacy `HVCALL_MAP_STATS_PAGE` and overlay-GPFN `HVCALL_MAP_STATS_PAGE2` when `mshv_use_overlay_gpfn()` is true. Port helpers cover create/delete/connect/disconnect/notify-empty.

Dependencies/integration: uses per-CPU hypercall input/output pages from core Hyper-V support, `mshv_root.vmm_caps`, and many Hyper-V ABI structs from `hvhdk.h`. Called extensively from partition, VP, debugfs, SynIC, and region-management code.

Risks: many wrappers assume hypercall status progresses via rep counts; incorrect `hv_repcomp()` handling would silently truncate or loop. Large-page conversions shift page counts and indices, so alignment bugs would corrupt mappings. Overlay-GPFN paths allocate/free pages in Linux and depend on hypervisor support matching `vmm_caps`. `hv_call_map_stats_page()` intentionally treats `HV_STATUS_INVALID_PARAMETER` for PARENT area as a compatibility fallback, which callers must understand.

Study notes: this file encodes most ABI details. Compare `hv_call_map_stats_page()` versus `hv_call_map_stats_page2()` and `hv_map_vp_state_page()` overlay logic when studying L1VH/root-partition differences.
