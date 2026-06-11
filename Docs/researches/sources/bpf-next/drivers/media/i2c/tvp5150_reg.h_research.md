# Research: sources/bpf-next/drivers/media/i2c/tvp5150_reg.h

Source group: `group-002153-527e907c0264`
Grouped report: `Docs/researches/groups/group-002153-527e907c0264_research.md`

## `sources/bpf-next/drivers/media/i2c/tvp5150_reg.h`
- Purpose: symbolic register map and bit definitions for TVP5150-family decoders.
- Important symbols/config: register offsets for input selection, crop/blanking, status, VBI FIFO/RAM, interrupt blocks, and chip ID/version fields; key bitfields include `TVP5150_MISC_CTL_*`, `TVP5150_INT_A_LOCK*`, and `VIDEO_STD_*`.
- Dependencies: included by `tvp5150.c`; no standalone logic.
- Integration role: centralizes hardware ABI constants so the driver can use regmap and debug dumps without raw literals.
- Risks/study notes: some naming preserves datasheet quirks (`INTT`, mixed “FACT/FACTOR” spellings); read/write legality is not encoded here, so correctness still relies on driver-side regmap tables and call sites.
