# Research: sources/bpf-next/drivers/media/dvb-frontends/lgdt330x.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgdt330x.h`
Public interface for LGDT3302/LGDT3303 support. It defines `lg_chip_type`, `struct lgdt330x_config` (chip choice, serial MPEG flag, PLL/TS callbacks, optional clock polarity flip, and a driver-filled `get_dvb_frontend` callback), plus the Kconfig-guarded `lgdt330x_attach()` API.

Integration role is board-level wiring for cards that need callback-based RF path selection and DMA/TS setup around the demod. Study note: `clock_polarity_flip` only applies to LGDT3303 and maps to alternate init tables in the C file rather than a standalone register toggle.
