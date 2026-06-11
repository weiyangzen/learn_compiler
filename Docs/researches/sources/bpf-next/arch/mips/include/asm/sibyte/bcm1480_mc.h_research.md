# Research: sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_mc.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_mc.h`
- Purpose: BCM1480 memory-controller bitfield catalog for channel-local and global registers: chip-select layout, row/column/bank mapping, DRAM commands/modes, DLL/drive tuning, ECC, and timing.
- Important symbols: `V_BCM1480_MC_CONFIG_DEFAULT`, DRAM command enums/macros (`K_/V_BCM1480_MC_COMMAND_*`), `V_BCM1480_MC_DRAMMODE_DEFAULT`, `V_BCM1480_MC_TIMING_DEFAULT`, DLL/ODT groups, and global ECC/interleave fields near the end.
- Dependencies: built entirely on `sb1250_defs.h` helpers (`_SB_MAKEMASK`, `_SB_MAKEVALUE`, `_SB_GETVALUE`) plus heavy `SIBYTE_HDR_FEATURE(1480, PASS2)` gating for DDR2/ODT/new timing fields.
- Integration role: paired with `bcm1480_regs.h` register offsets; board/early-memory code can compose 64-bit CSR values without hardcoding shifts or masks.
- Risks/study notes: this header mixes multiple register namespaces under repeated names like `S_BCM1480_MC_INTLV0`; several fields only exist on PASS2; and there is at least one naming inconsistency (`M_DATA_ECC_INVERT` uses the ECC shift symbol), so consumers need to cross-check register context carefully.
