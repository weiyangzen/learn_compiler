# Research: sources/bpf-next/drivers/iio/adc/dln2-adc.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/dln2-adc.c`
Purpose: IIO driver for the DLN-2 USB ADC adapter, supporting direct reads and periodic buffered scans via device-generated condition-met events.

Important symbols/configuration:
- Device protocol commands are encoded as `DLN2_CMD(...)`; nearly all functionality goes through `dln2_transfer*()` RPC-style exchanges.
- `struct dln2_adc` stores a cached sample period, a single trigger source channel, and a compact demux table translating the device’s fixed 8-channel payload into the active IIO scan layout.
- `dln2_adc_set_chan_period()` configures per-channel event generation; the driver elects the first enabled channel as the shared periodic trigger source.
- Scale is fixed at 3.3 V / 10 bits as `IIO_VAL_INT_PLUS_NANO`.

Dependencies and integration:
- Depends on the DLN2 MFD/transport layer and its async event callback registration.
- Uses an immutable IIO trigger owned by the device; event callback calls `iio_trigger_poll()`, trigger handler fetches all channel values in one command to keep scans synchronized.
- Active scan masks are reflected back into device channel enable state via `update_scan_mode()`.

Risks:
- Periodic buffering is built on one arbitrated trigger channel; if firmware treats per-channel timing/config differently, this abstraction may hide hardware limitations.
- `sample_period` is stored in milliseconds and clamped to `65535`; higher requested rates silently quantize through integer inversion.
- Demux logic assumes the device returns a dense fixed-order array of 8 little-endian 16-bit samples; any firmware ABI drift would corrupt scans.

Study notes:
- `dln2_adc_update_demux()` and `dln2_adc_trigger_h()` are the interesting parts; the rest is transport plumbing.
- Direct reads temporarily enable both port and channel, then issue `GET_VAL` twice because the first read after enable is known to return zero.
