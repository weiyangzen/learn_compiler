# Research: sources/bpf-next/drivers/media/dvb-frontends/atbm8830_priv.h

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/atbm8830_priv.h`
- Purpose: private state struct and ATBM8830 register map constants.
- Important symbols: `struct atbm_state`, `REG_*` definitions for demod run/reset, TS, IF/oscillator, AGC, status, and error counters.
- Dependencies: relies on visible `atbm8830_config` and DVB frontend types through includers.
- Integration role: centralizes the register addresses used throughout `atbm8830.c`.
- Risks: this file encodes hardware ABI directly; wrong register edits are catastrophic and hard to detect in code review alone.
- Study notes: multi-byte register comments clearly mark little-endian fields, which matters for readback and write sequencing.
