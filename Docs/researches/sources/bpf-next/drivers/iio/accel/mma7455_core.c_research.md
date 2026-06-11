# Research: sources/bpf-next/drivers/iio/accel/mma7455_core.c

Source group: `group-001923-8d450b9bb34c`
Grouped report: `Docs/researches/groups/group-001923-8d450b9bb34c_research.md`

## `sources/bpf-next/drivers/iio/accel/mma7455_core.c`
Purpose: shared IIO core for Freescale MMA7455L/MMA7456 3-axis accelerometers with triggered buffer support.

- Core register model:
  - WHOAMI check against `0x55`.
  - measurement mode via `MCTL`.
  - sample frequency via `CTL1.DFBW` mapped to exposed values `125` and `250`.
- Channels: 3 signed 10-bit accel channels plus soft timestamp; single fixed scale `153229` micro m/s².
- Data path:
  - `mma7455_drdy()` polls `STATUS.DRDY` up to 3 times with 20 ms sleeps.
  - `mma7455_read_raw()` blocks if buffer enabled, then reads LE16 and sign-extends.
  - trigger handler waits for DRDY, bulk-reads XYZ, pushes buffered sample.
- Probe flow: verify WHOAMI, allocate IIO device, set measurement mode, setup triggered buffer, register device.
- Integration role: transport-agnostic logic exported under namespace `IIO_MMA7455`.
- Risks:
  - `regmap_write()` setting `MCTL_MODE_MEASURE` in probe and `MCTL_MODE_STANDBY` in remove ignores return codes.
  - no PM support; device is kept measuring for lifetime after probe.
- Study note: buffer reads raw device format directly; userspace sees the scan layout described in `scan_type`.
