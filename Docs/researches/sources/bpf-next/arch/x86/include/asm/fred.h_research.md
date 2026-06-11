# Research: sources/bpf-next/arch/x86/include/asm/fred.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fred.h`
Defines x86 FRED opcodes/macros, stack-frame structures, event-data accessors, and runtime hooks for FRED entry/return and RSP0 management. It integrates alternative exception delivery with `pt_regs`, KVM entry shims, and MSR updates; important risks are config bifurcation (`CONFIG_X86_FRED`) and keeping stack/frame layout consistent with assembly entry code.
