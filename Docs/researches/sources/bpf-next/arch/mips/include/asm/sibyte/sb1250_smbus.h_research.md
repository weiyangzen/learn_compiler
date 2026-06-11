# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_smbus.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_smbus.h`
- Purpose: SMBus controller register definitions for frequency setup, control/status, start/command formatting, data/PEC registers, and extended formats on newer steppings.
- Important symbols: bus clock presets `K_SMB_FREQ_*`; transaction type field `S_SMB_TT` and `K_SMB_TT_*`; newer extended transfer/address/data format fields behind `SIBYTE_HDR_FEATURE(1250, PASS2) || ...`.
- Integration: consumed by SMBus/I2C controller code to build command words and decode controller state without open-coded shifts.
- Risks/study notes: feature guards mean command format differs by chip revision; callers must not assume `DFMT/AFMT/DIR` exist. `V_SPEC_MB(x)` is likely a naming typo for PEC value generation and can confuse readers/searches.
