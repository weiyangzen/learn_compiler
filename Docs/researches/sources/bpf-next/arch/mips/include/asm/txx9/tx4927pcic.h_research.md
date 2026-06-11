# Research: sources/bpf-next/arch/mips/include/asm/txx9/tx4927pcic.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/txx9/tx4927pcic.h`
- Detailed PCI controller register layout and bit definitions for the TX4927 host bridge.
- Important symbols: `struct tx4927_pcic_reg`, status/mask bits for host/PCI/DMA paths, window-enable flags, IDSEL-slot conversion, and setup/debug/IRQ prototypes such as `tx4927_pcic_setup()` and `tx4927_pcierr_interrupt()`.
- Study note: this is binary-tooling relevant because register packing and offsets must exactly match hardware; driver logic will depend on these masks.
