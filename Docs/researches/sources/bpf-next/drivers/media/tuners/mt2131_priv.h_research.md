# Research: sources/bpf-next/drivers/media/tuners/mt2131_priv.h

Source group: `group-002239-a77921359a54`
Grouped report: `Docs/researches/groups/group-002239-a77921359a54_research.md`

## `sources/bpf-next/drivers/media/tuners/mt2131_priv.h`
- Purpose: private register constants and per-device state for `MT2131`.
- Important symbols/config: register aliases like `MT2131_PWR`, `MT2131_UPC_1`, `MT2131_AGC_RL`, `MT2131_MISC_2`; frequency constants in kHz (`IF1=1220`, `IF2=44000`, `FREF=16000`); `struct mt2131_priv` stores config, I2C adapter, and cached frequency.
- Dependencies/integration: only consumed by `mt2131.c`.
- Risks: small private surface, but hardcoded IF/FREF values mean board-specific variations are not represented.
- Study notes: almost all hardware behavior in `mt2131.c` is keyed off these three constants.
