# Research: sources/bpf-next/arch/m68k/68000/ints.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/68000/ints.c`
- Purpose: generic interrupt-controller support for 68000/DragonBall systems plus trap/vector initialization.
- Important symbols: `process_int()` scans pending bits in `ISR` to derive IRQ numbers quickly; `intc_irq_mask/unmask()` manipulate `IMR`; `trap_init()` populates `_ramvec`; `init_IRQ()` sets `IVR = 0x40`, masks all interrupts, and installs `handle_level_irq`.
- Dependencies: CPU-specific register headers select `MC68EZ328`, `MC68VZ328`, or `MC68328`; low-level entry points are declared from assembly (`system_call`, `inthandler*`, `bad_interrupt`).
- Integration role: bridges hardware pending/mask registers to the generic Linux IRQ layer via `irq_chip` and `do_IRQ()`. Vector slots 65..71 map to distinct autovector handlers in `entry.S`.
- Risks/study notes: `process_int()` ignores its `vec` argument and resolves source solely from `ISR`; that matches the comment about EC000 limitations but is highly hardware-specific. `trap_init()` only explicitly initializes vectors 32 and 65..71; 72..255 default to `bad_interrupt`, leaving lower exception vectors to ROM/startup state.
