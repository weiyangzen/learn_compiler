# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_ldt.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_ldt.h`
- Purpose: HyperTransport/LDT type-1 configuration-space offsets and bitfields for the SB1250/112x bridge interface.
- Important symbols: register offsets `R_LDT_TYPE1_*`, 32-bit field helpers for device ID/class/header/status/bridge/link/SRI/error registers, and canonical vendor/device IDs.
- Dependencies: uses `sb1250_defs.h` and the `_32` bitfield helpers because config-space registers are treated as 32-bit values.
- Integration role: platform HT/LDT init code can program bridge/link behavior and decode link/error state without hardcoded masks.
- Risks/study notes: many comments explicitly assume a combined 32-bit read of command+status style registers; reading the wrong width or wrong offset would invalidate these masks.
