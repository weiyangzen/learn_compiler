# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_genbus.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_genbus.h`
- Purpose: generic-bus, PCMCIA, GPIO, and drive-strength field definitions for external bus timing and board I/O wiring.
- Important symbols: `M_/S_/V_/G_IO_*` timing/config fields, PCMCIA config/status bits, GPIO interrupt type encodings, and BCM1480-only PCMCIA mode / GPIO additional-type definitions.
- Dependencies: uses `sb1250_defs.h` feature gates so later-pass or BCM1480-only bus features appear conditionally.
- Integration role: paired with generic-bus register addresses from `sb1250_regs.h`/`bcm1480_regs.h` and board headers like `bigsur.h`.
- Risks/study notes: several fields change availability across passes, so a board driver that hardcodes burst, PCMCIA-mode, or extra GPIO interrupt behavior is not portable across the SiByte family.
