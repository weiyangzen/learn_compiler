# Research: sources/bpf-next/drivers/media/tuners/fc0012-priv.h

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/tuners/fc0012-priv.h`
- Purpose: private state for FC0012.
- Important symbols: `struct fc0012_priv` stores I2C adapter, config pointer, and last frequency/bandwidth.
- Dependencies: the public config type from `fc0012.h`.
- Integration role: minimal private container for the FC0012 driver.
- Risks: no cached register image or locking; state is intentionally sparse.
- Study notes: most FC0012 policy is in `fc0012.c`, not here.
