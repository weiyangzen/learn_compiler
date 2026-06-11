# Research: sources/bpf-next/drivers/media/dvb-frontends/stb0899_priv.h

Source group: `group-002121-a9baa59500c2`
Grouped report: `Docs/researches/groups/group-002121-a9baa59500c2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_priv.h`
- Purpose: private shared definitions for STB0899 implementation and algorithms.
- Important symbols/config: `dprintk` verbosity macro; field helpers like `MAKEWORD32`, `STB0899_GETFIELD`, `STB0899_SETFIELD_VAL`; enums for lock/search states, modcods, frames, FECs; `struct stb0899_internal` and `struct stb0899_state` hold algorithm working state and cached frontend parameters.
- Dependencies/integration: consumed by both `stb0899_drv.c` and `stb0899_algo.c`; assumes bitfield offsets/widths from `stb0899_reg.h`.
- Risks: macros do not protect against side effects and assume bit widths fit `1 << width`; `search_lock` is declared in state but no visible initialization/use exists in this subset.
- Study notes: `internal` is the real algorithm state machine; many reported metrics and subsequent tune defaults come from values stored here after successful acquisition.
