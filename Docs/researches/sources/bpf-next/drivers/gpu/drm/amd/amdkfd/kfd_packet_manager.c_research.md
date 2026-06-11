# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager.c

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager.c`
- Purpose: common packet-manager control plane for building runlist IBs, choosing ASIC-specific PM4 encoders, and submitting scheduler packets on the privileged kernel queue.
- Important symbols/configuration: `pm_calc_rlib_size`, `pm_allocate_runlist_ib`, `pm_create_runlist_ib`, `pm_init`, `pm_send_runlist`, `pm_send_set_resources`, `pm_send_query_status`, `pm_send_unmap_queue`, `pm_config_dequeue_wait_counts`; oversubscription flags cover process count, compute queue count, GWS, and mixed XNACK mode.
- Dependencies: `device_queue_manager` counters and queue lists, `kernel_queue_*` APIs, per-ASIC `packet_manager_funcs` (`kfd_vi_pm_funcs`, `kfd_v9_pm_funcs`, `kfd_aldebaran_pm_funcs`), GTT SA allocation, and ASIC/IP selection macros from `kfd_priv.h`.
- Integration role: serializes HWS/MES command submission behind `pm->lock`; builds a runlist IB from active process/queue state, then emits a `RUN_LIST` packet on HIQ.
- Risks: `inc_wptr` only warns on IB overflow; runlist construction depends on packet size accounting staying exact; XNACK-conflict handling does a two-pass process grouping, so queue ordering is scheduler-visible; `pm->allocated`/`pm_release_ib` lifecycle is shared across debugfs and submission paths.
- Study notes: the generic layer is mostly policy and buffer management; actual packet bit layouts live in the VI/v9 backend files.
