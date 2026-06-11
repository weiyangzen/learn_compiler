## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_mst_topology.c`
- Core DP MST helper implementation: manages topology discovery, sideband message transport/parsing, remote DPCD/I2C access, payload allocation, suspend/resume reprobe, debug dumping, and DRM atomic integration.
- Important symbols:
  - Sideband protocol helpers: `drm_dp_encode_sideband_req()`, `drm_dp_decode_sideband_req()`, header/data CRC functions, request/reply parsers for `LINK_ADDRESS`, `ENUM_PATH_RESOURCES`, `REMOTE_DPCD_*`, `REMOTE_I2C_*`, `QUERY_STREAM_ENC_STATUS`.
  - Topology objects/refcounts: `drm_dp_mst_branch`, `drm_dp_mst_port`, dual `topology_kref` vs `malloc_kref`, plus optional ref-history tracking under `CONFIG_DRM_DEBUG_DP_MST_TOPOLOGY_REFS`.
  - Work/queues: `tx_msg_downq`, `up_req_work`, `work` (probe), `delayed_destroy_work`, `tx_waitq`; locking split across `lock`, `qlock`, `probe_lock`, `delayed_destroy_lock`, `up_req_lock`.
  - Payload/atomic APIs: `drm_dp_add_payload_part1/part2()`, `drm_dp_remove_payload_part1/part2()`, `drm_dp_atomic_find_time_slots()`, `drm_dp_mst_atomic_check[_mgr]()`, `drm_dp_mst_atomic_setup_commit()`, `drm_dp_mst_atomic_wait_for_dependencies()`.
  - Driver-facing helpers: `drm_dp_mst_topology_mgr_init/destroy/set_mst/suspend/resume()`, `drm_dp_mst_hpd_irq_handle_event()`, `drm_dp_mst_detect_port()`, `drm_dp_mst_edid_read()`, `drm_dp_mst_dsc_aux_for_port()`.
- Dependencies visible here: DRM DP AUX/DPCD helpers, DRM atomic/private state machinery, connector/EDID helpers, Linux workqueues/waitqueues/kref/list APIs, I2C adapter registration, GUID utilities.
- Integration role: this is the main MST control plane between DRM drivers and downstream branch/sink devices. Drivers initialize the manager, forward HPD IRQ events into it, use its atomic helpers during modesets, and rely on it to mirror hardware topology into DRM connectors and payload state.
- Risks and tricky areas:
  - Refcount model is intentionally nontrivial; misuse of topology vs malloc refs can produce UAF/leak behavior. The in-file docs are essential.
  - Message assembly/parsing is stateful and concurrent; correctness depends on header validation, CRC checks, queue ordering, and matching reply type/request type.
  - Several operations degrade to `-EIO/-EINVAL/-ENOSPC` after topology races; code often retries by rediscovery rather than strong transactional guarantees.
  - Fixed waits/timeouts (`4000 ms` sideband reply, `3000 ms` ACT) and polling fallback imply hardware-specific timing sensitivity.
  - `QUERY_STREAM_ENC_STATUS` parsing explicitly notes spec-vs-reality mismatch on some HDCP topologies.
- Study notes: read this in layers: `encode/decode` path, `tx/rx queue` path, refcounting docs, topology mutation (`LINK_ADDRESS` / CSN), then payload/atomic state. The exported symbols outline the public MST helper surface.

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_mst_topology_internal.h`
- Minimal internal header for selftests only; it exposes sideband request encode/decode/dump helpers that are intentionally not part of the normal public driver header surface.
- Important symbols: `drm_dp_encode_sideband_req()`, `drm_dp_decode_sideband_req()`, `drm_dp_dump_sideband_msg_req_body()`.
- Dependencies are deliberately small: forward declarations for `drm_dp_sideband_msg_req_body`, `drm_dp_sideband_msg_tx`, and `drm_printer`.
- Integration role: lets selftests exercise message codec/debug formatting logic implemented in `drm_dp_mst_topology.c` without exposing more MST internals.
- Risks: header guard name (`_DRM_DP_MST_HELPER_INTERNAL_H_`) does not match filename textually but is consistent internally; functionality is narrow and coupled to concrete structs defined elsewhere.
- Study note: treat this as a test seam, not a topology abstraction layer.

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
