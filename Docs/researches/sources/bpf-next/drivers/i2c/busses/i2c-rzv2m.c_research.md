# Research: sources/bpf-next/drivers/i2c/busses/i2c-rzv2m.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-rzv2m.c`
- Purpose/integration: Renesas RZ/V2M I2C master driver using one interrupt/completion per byte phase, with runtime PM and shared reset deassertion at probe.
- Important symbols/config: timing is precomputed into `IICB0WL/IICB0WH` by `rzv2m_i2c_clock_calculate()` from DT `i2c_timings`; message flow is explicit start -> address -> bytewise send/receive -> optional stop; functionality includes 10-bit addressing but excludes SMBus quick.
- Risks/study notes: bus speed support is strict: only exact standard-mode and fast-mode are accepted; read path toggles `SLWT/SLAC` differently for the last byte, so last-byte handling is the critical place to study; error recovery is simplistic, using STOP on NACK and full reinit on other errors.
