# Research: sources/bpf-next/drivers/gpu/drm/display/drm_dp_mst_topology.c

Source group: `group-001624-647aa38408f9`
Grouped report: `Docs/researches/groups/group-001624-647aa38408f9_research.md`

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
