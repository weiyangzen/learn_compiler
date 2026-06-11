# Research: sources/bpf-next/drivers/staging/greybus/camera.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/camera.c`
- Purpose: Greybus camera management/data driver. It binds a bundle with exactly two CPorts, negotiates stream configuration, manages a separate offloaded data connection for CSI-2 transport, exposes a host-facing `gb_camera_module`, and provides debugfs hooks for manual protocol testing.
- Important symbols: `struct gb_camera` is the core state holder; `gb_fmt_info[]` maps Greybus pixel formats to V4L2 media bus codes and bits-per-pixel; `gb_camera_operation_sync_flags()` is the custom short-response request wrapper; `gb_camera_configure_streams()` drives configure/unconfigure and PM lifetime; `gb_camera_setup_data_connection()` creates the CDSI1 data path and programs APB CSI TX.
- Configuration/protocol details: stream config responses are validated by `gb_camera_configure_streams_validate_response()` for padding and stream count; packet size is recomputed in `gb_camera_get_max_pkt_size()` and must match firmware-reported `max_pkt_size` for packed formats; CSI setup hardcodes 4 data lanes and derives clock from `resp->data_rate` plus a fixed margin.
- Dependencies/integration: depends on Greybus core ops/connections/runtime PM/SVC power-mode helpers, V4L2 media bus enums, AP bridge CSI control (`gb_hd_output()` with `GB_APB_REQUEST_CSI_TX_CONTROL`), and the external host camera registration API declared in `gb-camera.h`.
- Risks: format mapping fallback helpers `gb_camera_mbus_to_gb()` / `gb_camera_gb_to_mbus()` silently fall back to the first table entry on unknown formats; APB/CDSI assumptions are ES2-specific and hardcoded; teardown during error paths is subtle because PM refs are intentionally held across configured state; metadata unsolicited events are only logged, not surfaced upward.
- Study notes: the debugfs parsers (`configure_streams`, `capture`, `flush`) are useful for understanding wire format expectations; suspend/resume simply disable/re-enable connections and assume higher-level state remains valid.
