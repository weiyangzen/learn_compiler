# Research: sources/bpf-next/arch/m68k/68000/dragen2.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/68000/dragen2.c`
- Purpose: board-specific early hardware init for the Dragon Engine II (`CONFIG_DRAGEN2`) and board reset implementation.
- Important symbols: `dragen2_reset()` hard-disables IRQs, optionally powers down LCD/backlight, then executes a `reset` and jumps through ROM vectors at `0x04000000`; `init_dragen2()` installs `mach_reset` and configures chip selects, CS8900 Ethernet GPIOs, interrupt polarity, and optional LCD controller registers.
- Dependencies: relies on `machdep` hooks (`mach_reset`), DragonBall register definitions from `<asm/MC68VZ328.h>`, board helpers from `"m68328.h"`, and `screen_bits` from `"screen.h"` when `CONFIG_INIT_LCD` is set.
- Integration role: selected indirectly by `config_BSP()` in `m68328.c`; this is the per-board layer beneath the generic 68000 startup/interrupt/timer code.
- Risks/study notes: contains busy-wait reset timing (`for (i = 0; i < 32000; ++i);`), hard-coded physical addresses and GPIO semantics, and no readback/acknowledgement on most register writes. LCD init differs from `head.S` early-boot LCD paths, so display state can change across boot stages.
