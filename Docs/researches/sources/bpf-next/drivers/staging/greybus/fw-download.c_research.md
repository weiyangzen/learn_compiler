# Research: sources/bpf-next/drivers/staging/greybus/fw-download.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/fw-download.c`
- Purpose: serves firmware blobs to a Greybus module over the firmware-download protocol using host-side firmware files requested from Linux firmware infrastructure.
- Important symbols: `struct fw_request` tracks one pending firmware session, timeout work, kref, and allocated `firmware_id`; `struct fw_download` owns the request list, `ida`, mutex, and connection; protocol handlers are `fw_download_find_firmware()`, `fw_download_fetch_firmware()`, and `fw_download_release_firmware()`.
- Configuration/protocol details: firmware names are built from interface/manufacturer/product IDs plus a module-provided tag; IDs are allocated from `1..255`; timeout policy uses `MIN_FETCH_SIZE` and `NEXT_REQ_TIMEOUT_J` to derive a total release deadline and a 1-second per-request watchdog.
- Dependencies/integration: uses Linux `request_firmware()` / `release_firmware()`, delayed work, `ida`, and Greybus operation request/response allocation. Initialized from `fw-core.c` via `gb_fw_download_connection_init()`.
- Risks: timed-out requests permanently consume their firmware ID to avoid stale-module confusion, which can exhaust the 8-bit namespace after enough failures; concurrency relies on list mutex + kref discipline and delayed-work cancellation being correct; a misbehaving module can cause repeated timeout churn.
- Study notes: this file has a careful lifetime model. Follow `find_firmware()` -> `get_fw_req()` / `free_firmware()` -> `fw_req_release()` to understand why request objects can survive past list removal.
