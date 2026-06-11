# Research: sources/bpf-next/drivers/media/usb/dvb-usb/cinergyT2-core.c

Source group: `group-002249-e0c7e05a2c9f`
Grouped report: `Docs/researches/groups/group-002249-e0c7e05a2c9f_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/cinergyT2-core.c`
Purpose: Core USB driver for the TerraTec/qanu Cinergy T2 DVB-T adapter. It controls streaming and power over a simple endpoint-1 command protocol, attaches the frontend, polls the remote, and registers the device with `dvb-usb`.

Important symbols/configuration:
- `struct cinergyt2_state`: shared command buffer plus RC repeat counter.
- USB command helpers are inline in feature functions rather than abstracted:
  - `cinergyt2_streaming_ctrl()` sends `CINERGYT2_EP1_CONTROL_STREAM_TRANSFER`.
  - `cinergyt2_power_ctrl()` sends `CINERGYT2_EP1_SLEEP_MODE`.
  - `cinergyt2_frontend_attach()` attaches the frontend then requests firmware version via `CINERGYT2_EP1_GET_FIRMWARE_VERSION`.
- RC support:
  - `rc_map_cinergyt2_table[]` maps remote scancodes to keycodes.
  - `RC_REPEAT_DELAY` and `repeatable_keys[]` gate repeat generation.
  - `cinergyt2_rc_query()` polls `CINERGYT2_EP1_GET_RC_EVENTS`, treats `0xff` as repeat, and uses `dvb_usb_nec_rc_key_to_event()` after hacking the buffer so checksum/custom fields fit what the helper expects.
- `cinergyt2_properties`: one frontend, bulk stream endpoint `0x02`, control endpoint `1`, power callback, legacy RC polling, single warm USB ID.

Dependencies:
- `cinergyT2.h` for command IDs and protocol structs.
- `cinergyT2-fe.c` via `cinergyt2_fe_attach()`.
- `dvb-usb` core.

Integration role:
- Top-level USB binding and common control plane for the Cinergy T2. The actual tuner/status protocol specifics live in the frontend file.

Risks:
- `frontend_attach()` allocates/attaches frontend before validating device responsiveness; on the error path it manually calls `release()` but leaves behavior dependent on attach success ordering.
- RC decode path depends on a protocol-specific hack (`st->data[2] = ~st->data[1]`) to satisfy the generic NEC helper.
- No firmware-download path is present; driver assumes a warm device.

Study notes:
- This device protocol is much simpler than AF9005: one-byte command IDs over the generic bulk control endpoint.
- RC repeat handling is host-side stateful rather than device-provided.
