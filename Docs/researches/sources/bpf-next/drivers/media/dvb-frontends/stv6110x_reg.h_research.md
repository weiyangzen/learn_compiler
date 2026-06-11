# Research: sources/bpf-next/drivers/media/dvb-frontends/stv6110x_reg.h

Source group: `group-002126-42088bdf88bc`
Grouped report: `Docs/researches/groups/group-002126-42088bdf88bc_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv6110x_reg.h`
- Register/bitfield metadata for the STV6110x 8-byte register map.
- Important content: byte indices (`STV6110x_CTRL1`..`STAT3`) and corresponding `OFFST_`/`WIDTH_` definitions for every bitfield used by the private macros.
- Integration role: this header is the schema behind all `STV6110x_SETFIELD`/`GETFIELD` calls in `stv6110x.c`.
- Risk/study note: there is no validation layer; a wrong width/offset silently breaks programming and readback across the whole tuner control path.
