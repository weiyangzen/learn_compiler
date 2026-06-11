# Research: sources/bpf-next/drivers/hsi/hsi_core.c

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/hsi_core.c`
- Purpose: core HSI bus/framework implementation. It defines the `hsi` bus, allocates controllers/ports/messages, registers controllers and client drivers, parses DT HSI clients, and mediates async transfer, port claim, and event APIs.
- Important symbols: bus plumbing (`hsi_bus_type`, `hsi_bus_match`, `modalias`), object lifecycle (`hsi_alloc_controller`, `hsi_put_controller`, `hsi_alloc_msg`, `hsi_free_msg`), port ownership/event APIs (`hsi_claim_port`, `hsi_release_port`, `hsi_register_port_event`, `hsi_event`), and DT helpers (`hsi_add_clients_from_dt`, `hsi_get_channel_id_by_name`).
- Dependencies/integration: controller drivers provide per-port ops through `struct hsi_port`; client drivers register with `hsi_register_client_driver`; board-file and DT enumeration both feed client creation. `ssi_protocol` and `omap_ssi_*` sit directly on this framework.
- Risks: `hsi_get_channel_id_by_name()` assumes `channel.name` is non-NULL and uses `strcmp()` directly; DT parsing hardcodes accepted strings for mode/flow/arbitration; client registration paths duplicate channel arrays and rely on device core release callbacks for cleanup. Some APIs can call completion synchronously, so callers must be re-entrant-safe.
- Study notes: `hsi_async()` is the narrow waist between clients and controllers. `hsi_add_client_from_dt()` shows the DT ABI for HSI consumers, including channel name/id arrays and mode/speed properties.
