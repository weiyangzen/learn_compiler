# Research: sources/bpf-next/arch/mips/lib/multi3.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/multi3.c`
Purpose: provide `__multi3` 128-bit multiply helper only for a narrow compiler/CPU combination.

Important symbols/configuration: compiled only on `CONFIG_64BIT && CONFIG_CPU_MIPSR6 && GCC < 10`; uses `dmulu`/`dmuhu` to compute low 128 bits from split high/low halves in `TWunion`.

Dependencies/integration: fixes old GCC suboptimal intrinsic emission for mips64r6.

Risks: absent outside that narrow config window by design.

Study notes: this is a targeted ABI workaround, not a general arithmetic library.
