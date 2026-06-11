# Research: sources/bpf-next/drivers/media/dvb-frontends/stb0899_algo.c

Source group: `group-002121-a9baa59500c2`
Grouped report: `Docs/researches/groups/group-002121-a9baa59500c2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_algo.c`
- Purpose: core acquisition/search algorithms for STB0899 across DVB-S and DVB-S2, including symbol-rate programming, subrange scanning, derotator control, timing/carrier/data lock, and DVB-S2 UWP/CSM/BTR/CRL setup.
- Important symbols/config: `stb0899_set_srate()`, `stb0899_dvbs_algo()`, `stb0899_dvbs2_algo()` are the main entry points; many helpers manipulate `state->internal` fields such as `derot_freq`, `sub_range`, `inversion`, `modcod`, and `master_clk`.
- Dependencies/integration: relies on low-level register access/macros from `stb0899_drv.c`, `stb0899_priv.h`, and `stb0899_reg.h`; uses tuner callbacks indirectly through gate control and config hooks.
- Risks: algorithm code is timing-sensitive and full of empirically tuned constants; loops often depend on polling plus sleeps with limited error reporting; integer math and sign handling are dense, so unit mistakes or overflow bugs would be hard to spot.
- Study notes: DVB-S path is a staged search (`timing -> carrier -> data -> range`); DVB-S2 path is more state-machine oriented, with recalculated decimation/loop gains and fallback to IQ inversion toggle on failed FEC lock.
