# Research: sources/bpf-next/drivers/media/tuners/tua9001_priv.h

Source group: `group-002242-3a369d061dd8`
Grouped report: `Docs/researches/groups/group-002242-3a369d061dd8_research.md`

## `sources/bpf-next/drivers/media/tuners/tua9001_priv.h`
- Purpose: private definitions shared inside the TUA9001 implementation.
- Important symbols: `struct tua9001_reg_val` for register scripts; `struct tua9001_dev` holding frontend, `i2c_client`, and regmap.
- Dependencies: `tua9001.h`, `linux/math64.h`, `linux/regmap.h`.
- Integration role: keeps driver-private state out of the public header.
- Risks: none beyond ordinary internal struct coupling.
- Study notes: useful for reading `tua9001.c`; no standalone behavior.
