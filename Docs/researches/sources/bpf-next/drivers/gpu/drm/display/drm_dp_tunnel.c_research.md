# Research: sources/bpf-next/drivers/gpu/drm/display/drm_dp_tunnel.c

Source group: `group-001624-647aa38408f9`
Grouped report: `Docs/researches/groups/group-001624-647aa38408f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_tunnel.c`
- Implements DP tunnel management, especially USB4/DP tunneling bandwidth allocation mode, tunnel grouping, tunnel state tracking, and atomic per-stream bandwidth accounting.
- Important symbols:
  - Register compaction helpers: `dptun_info_regs`, `read_tunnel_regs()`, `tunnel_reg_*()` parse a sparse DPCD register set with minimal AUX reads.
  - Runtime objects: `drm_dp_tunnel_mgr`, `drm_dp_tunnel_group`, `drm_dp_tunnel`, `drm_dp_tunnel_state`, `drm_dp_tunnel_group_state`.
  - Lifecycle/APIs: `drm_dp_tunnel_mgr_create/destroy()`, `drm_dp_tunnel_detect()`, `drm_dp_tunnel_destroy()`, `drm_dp_tunnel_enable_bw_alloc()`, `drm_dp_tunnel_disable_bw_alloc()`, `drm_dp_tunnel_alloc_bw()`, `drm_dp_tunnel_update_state()`, `drm_dp_tunnel_handle_irq()`.
  - Atomic APIs: `drm_dp_tunnel_atomic_get_state()`, `drm_dp_tunnel_atomic_set_stream_bw()`, `drm_dp_tunnel_atomic_get_required_bw()`, `drm_dp_tunnel_atomic_check_stream_bws()`.
- Dependencies visible here: DRM private object atomic state helpers, DP/DPCD tunneling register definitions from `drm_dp.h`/`drm_dp_helper.h`, AUX read/write helpers, `ref_tracker` for debug builds, waitqueues for BW request completion.
- Integration role: sits beside core DP link handling and lets drivers reason about tunnel-level bandwidth, especially where multiple tunnels share a group-wide budget. Atomic state stores per-stream BW requests and checks them against per-tunnel DPRX limits and per-group available BW.
- Risks and tricky areas:
  - Tunnel objects enter a permanent error state via `has_io_error`; callers must destroy/recreate after AUX failures.
  - Group bandwidth is inferred from one tunnel’s estimated BW plus peers’ allocated BW; stale peer state or lost notifications can skew availability until `update_state()`.
  - Validation is strict about register consistency; changing driver/group IDs, BW granularity, or unsupported allocations invalidates the tunnel.
  - Stream tracking uses `u32 stream_mask`; IDs are bounded by mask width and reshaping reallocates `stream_bw`.
  - `allocate_tunnel_bw()` waits up to 3 seconds for completion and depends on IRQ-driven wakeups plus status polling semantics.
- Study notes: first map the object model (`mgr -> groups -> tunnels` plus atomic group state), then follow detection/validation, then bandwidth mode enable/update/allocation, and finally atomic stream accounting.
