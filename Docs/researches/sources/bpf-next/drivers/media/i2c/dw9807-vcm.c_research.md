# Research: sources/bpf-next/drivers/media/i2c/dw9807-vcm.c

Source group: `group-002134-4fdcad8c0ab4`
Grouped report: `Docs/researches/groups/group-002134-4fdcad8c0ab4_research.md`

## `sources/bpf-next/drivers/media/i2c/dw9807-vcm.c`
- Purpose: autofocus VCM driver for DW9807, exposing one focus control and using explicit device-busy polling before DAC writes.
- Important symbols: `dw9807_i2c_check()` reads `DW9807_STATUS_ADDR`; `dw9807_set_dac()` uses `readx_poll_timeout()` to wait until the device is not busy before sending the 10-bit position split into MSB/LSB bytes; `dw9807_vcm_suspend/resume()` step the lens down/up and toggle the control register for power state.
- Control/runtime model: only `V4L2_CID_FOCUS_ABSOLUTE` is exposed; runtime PM and system sleep both reuse the same gradual motion helpers.
- Dependencies: raw I2C send/recv, `iopoll` timeout helpers, runtime PM, V4L2 subdev/control registration.
- Risks: no regulator/GPIO power integration, so actual power sequencing is assumed to be internal or externally managed; busy polling uses a small fixed retry budget; probe does not validate hardware identity.
- Study notes: the main differentiator here is bus-status polling before each DAC write, which is absent from the simpler DW9714 flow.
