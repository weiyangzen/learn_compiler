# Research: sources/bpf-next/arch/m68k/include/asm/amipcmcia.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/amipcmcia.h`
- Thin Amiga PCMCIA helper layer on top of Gayle: exported control functions, inline status/IRQ helpers, voltage/speed enums, and CIS tuple ID constants.
- Integration role is board-specific PCMCIA socket handling. Visible behavior note: `pcmcia_ack_int()` ignores its `intreq` argument and always writes `0xf8`, so the API shape suggests per-bit ack but the implementation is whole-register style.
