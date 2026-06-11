# Research: sources/bpf-next/arch/x86/include/asm/math_emu.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/math_emu.h`
- Purpose: tiny definition for x87 device-not-present / math emulation stack state.
- Key symbols/config: `struct math_emu_info { long ___orig_eip; struct pt_regs *regs; }`.
- Dependencies/integration: meant to match saved interrupt-stack layout for old math emulation paths.
- Risks: layout-sensitive by definition; it documents stack contract rather than active logic.
- Study notes: historical/compatibility header.
