# Research: sources/bpf-next/drivers/media/dvb-frontends/as102_fe_types.h

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/as102_fe_types.h`
- Purpose: protocol/ABI type header for AS10x tuning, TPS, status, stats, filters, and register access payloads.
- Important symbols: enum-like macro values for bandwidth/modulation/FEC/guard/transmission/tune-state, plus packed structs such as `as10x_tune_args`, `as10x_tune_status`, `as10x_demod_stats`.
- Dependencies: none beyond standard integer types.
- Integration role: shared wire-format vocabulary between `as102_fe.c` and whatever backend implements `as102_fe_ops`.
- Risks: all enums are macros and all structs are `__packed`, so any transport/backend code must respect exact layout and endianness expectations.
- Study notes: this file is the best source for interpreting backend command semantics; `TUNE_STATUS_*` values are especially important for status translation.
