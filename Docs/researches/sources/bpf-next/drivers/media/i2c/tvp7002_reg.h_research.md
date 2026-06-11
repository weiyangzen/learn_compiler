# Research: sources/bpf-next/drivers/media/i2c/tvp7002_reg.h

Source group: `group-002153-527e907c0264`
Grouped report: `Docs/researches/groups/group-002153-527e907c0264_research.md`

## `sources/bpf-next/drivers/media/i2c/tvp7002_reg.h`
- Purpose: register-offset header for TVP7002.
- Important symbols/config: defines the full low-level register space for PLL, clamp, sync, gain/offset, status counters, active-video windowing, and YUV coefficient programming.
- Dependencies: consumed by `tvp7002.c`.
- Integration role: provides the numeric ABI for the large default/per-mode register tables and manual register accesses.
- Risks/study notes: this header is purely declarative, so semantic meaning lives in the driver and datasheet; reserved holes are documented but not strongly typed, which matters because the driver still programs some reserved addresses.
