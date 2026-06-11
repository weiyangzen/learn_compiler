# Research: sources/bpf-next/arch/riscv/include/asm/kdebug.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kdebug.h`
Defines a tiny `die_val` enum for trap/oops reporting, although the include guard name still says ARC. The mismatch is a small maintenance smell but not a functional issue in this header alone.
