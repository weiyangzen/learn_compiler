# Research: sources/bpf-next/drivers/media/dvb-frontends/rtl2832_sdr.c

Source group: `group-002120-0f3a1b48ea08`
Grouped report: `Docs/researches/groups/group-002120-0f3a1b48ea08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/rtl2832_sdr.c`
- Purpose: V4L2 SDR capture driver layered on RTL2832 USB streaming, reusing the demod register map and tuner controls to expose raw I/Q data.
- Important symbols/config:
  - `rtl2832_sdr_dev` combines V4L2/VB2 state, URB pools, buffer queues, tuner/ADC frequencies, and controls.
  - `formats[]` supports native `V4L2_SDR_FMT_CU8` plus optional emulated `CU16LE`.
  - `rtl2832_sdr_set_adc()` reprograms demod registers into SDR mode, sets IF path, sample rate, low-pass filter, FSM, PID filter, and tuner-specific RF settings.
  - URB path: `rtl2832_sdr_alloc_stream_bufs()`, `rtl2832_sdr_alloc_urbs()`, `rtl2832_sdr_submit_urbs()`, `rtl2832_sdr_urb_complete()`.
  - V4L2 entry points cover tuner/frequency enumeration, format negotiation, and streaming lifecycle.
- Dependencies/integration:
  - Depends on `rtl2832_sdr_platform_data`, `dvb_usb_device`, tuner `v4l2_subdev` hooks, VB2, USB core, and shared demod `regmap`.
  - It is a platform driver rather than direct I2C/USB demod driver.
- Risks:
  - In `rtl2832_sdr_set_adc()`, many tuner-specific `regmap_write()` calls overwrite `ret` without checking intermediate failures; only the last failure in a block is surfaced.
  - Streaming path assumes URB resubmission succeeds in completion handler and does not handle submit errors there.
  - `dev->udev` disconnection handling is lock-sensitive and spread across queueing and removal paths.
- Study notes:
  - This file is effectively an SDR-mode personality for RTL2832, not just a thin wrapper.
  - The SDR path bypasses normal DVB demod usage and programs the chip into ADC/raw-stream mode.
