# Research: sources/bpf-next/drivers/nfc/fdp/Makefile

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/fdp/Makefile`
- Purpose: build rules for FDP NFC core and I2C transport.
- Important symbols/config: `fdp.o` is the core object; `fdp_i2c.o` is a composite built from `i2c.o`.
- Integration/risk/study notes: the layout matches the code split in `fdp.c` versus `i2c.c`; transport-specific glue stays minimal and depends on the exported probe/remove helpers in the core.
