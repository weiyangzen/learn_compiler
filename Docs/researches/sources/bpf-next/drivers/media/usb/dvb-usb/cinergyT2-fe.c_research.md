# Research: sources/bpf-next/drivers/media/usb/dvb-usb/cinergyT2-fe.c

Source group: `group-002249-e0c7e05a2c9f`
Grouped report: `Docs/researches/groups/group-002249-e0c7e05a2c9f_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/cinergyT2-fe.c`
Purpose: Frontend implementation for the Cinergy T2 DVB-T adapter. It converts DVB properties into a device TPS bitfield, sends tune requests, caches tuner status, and exposes the DVB frontend ops.

Important symbols/configuration:
- `compute_tps()`: encodes code rates, modulation, transmission mode, guard interval, and hierarchy into a 16-bit TPS word. Invalid/auto values fall back to zero-coded defaults.
- `struct cinergyt2_fe_state`: embedded frontend, parent device pointer, private command buffer/mutex, and last `dvbt_get_status_msg`.
- Status readers:
  - `cinergyt2_fe_read_status()` issues `CINERGYT2_EP1_GET_TUNER_STATUS`, caches the structured reply, and derives `fe_status` bits from `gain` and `lock_bits`.
  - `read_ber`, `read_unc_blocks`, `read_signal_strength`, `read_snr` read cached status fields rather than polling separately.
- Tuning:
  - `cinergyt2_fe_set_frontend()` fills `struct dvbt_set_parameters_msg` with `cmd`, kHz frequency, bandwidth code, and computed TPS, then sends it with `dvb_usb_generic_rw`.
  - `cinergyt2_fe_get_tune_settings()` sets `min_delay_ms = 800`.
- `cinergyt2_fe_ops` declares DVB-T capability set and operation hooks.

Dependencies:
- `cinergyT2.h` for protocol structs, command IDs, and `DRIVER_NAME`.
- `dvb-usb` transport via the parent device.

Integration role:
- Adapter-specific frontend logic attached by `cinergyT2-core.c`. It is the protocol translator between Linux DVB frontend properties and the Cinergy endpoint-1 command/status format.

Risks:
- Status-derived metrics depend on `read_status()` having run recently; `read_ber`/`read_snr` do not refresh hardware themselves.
- `compute_tps()` silently substitutes defaults for unsupported/auto values, which may hide caller mistakes.
- `freq` is truncated from Hz to kHz.

Study notes:
- The protocol is structured and documented enough that messages are represented as packed structs, unlike AF9005’s raw register programming.
- `lock_bits` interpretation is central to understanding status behavior.
