# Research: sources/bpf-next/arch/mips/include/asm/sibyte/bigsur.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/bigsur.h`
- Purpose: board descriptor for the BigSur BCM91x80A/B platform, defining board name, feature flags, and generic-bus chip-select/GPIO/interrupt assignments for LEDs, IDE, and PCMCIA.
- Important symbols: `SIBYTE_BOARD_NAME`, `SIBYTE_HAVE_PCMCIA`, `SIBYTE_HAVE_IDE`, `LEDS_CS/LEDS_PHYS`, `IDE_CS/IDE_PHYS`, `PCMCIA_CS/PCMCIA_PHYS`, and derived interrupt numbers like `K_INT_GB_IDE`.
- Dependencies: includes `sb1250.h` and `bcm1480_int.h`; activation is Kconfig-driven via `CONFIG_SIBYTE_BIGSUR`.
- Integration role: supplies board-local constants consumed by generic board bring-up and low-level drivers via `board.h`.
- Risks/study notes: every resource definition is compile-time conditional, so generic code must tolerate features disappearing when the matching `SIBYTE_HAVE_*` macro is absent.
