# Research: sources/bpf-next/drivers/media/dvb-frontends/stv0367_priv.h

Source group: `group-002122-7529cc02ff08`
Grouped report: `Docs/researches/groups/group-002122-7529cc02ff08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv0367_priv.h`
- Purpose: Private macros and enums shared internally by `stv0367.c`.
- Important symbols: utility macros `MIN`, `MAX`, `INRANGE`, `LSB/MSB/MMSB`; DVB-T state enums like `stv0367_ter_signal_type`, `stv0367_ts_mode`, `stv0367_clk_pol`, `stv0367_ter_bw`, `stv0367_ter_mode`, `stv0367_ter_if_iq_mode`; DVB-C enums `stv0367cab_mod`, `stv0367_cab_signal_type`; monitor struct `stv0367_cab_signal_info`.
- Dependencies: None beyond basic C preprocessing.
- Integration role: Defines the private semantic vocabulary used throughout the STV0367 implementation for acquisition states, TS routing, and modulation selection.
- Risks: It redefines common macros and even `NULL`, which is fragile in kernel code if included broadly; several unused enums are left under `#if 0`, showing legacy API baggage.
- Study notes: This header is key for decoding the many integer state values in `stv0367.c`. The enums explain what the acquisition functions mean when they return `FE_TER_*` or `FE_CAB_*` states.
