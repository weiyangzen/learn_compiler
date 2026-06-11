# Research: sources/bpf-next/drivers/media/dvb-frontends/lgdt330x_priv.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgdt330x_priv.h`
Private register map for the LGDT3302/LGDT3303 driver. `enum I2C_REG` names the small 8-bit register space used by the implementation, especially status, AGC, demux, error, and packet-counter registers.

It has no behavior itself but is the ABI between the readable driver logic and raw register constants. Study note: because the main C file mixes these symbolic names with some raw literals, this header is useful for understanding only part of the register interactions.
