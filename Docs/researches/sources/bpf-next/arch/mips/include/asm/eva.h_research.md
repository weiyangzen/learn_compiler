# Research: sources/bpf-next/arch/mips/include/asm/eva.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/eva.h`
- Purpose: assembler hook for Enhanced Virtual Addressing early initialization.
- Important symbols/config: under `CONFIG_EVA`, macro `eva_init` expands to platform-supplied `platform_eva_init` from `kernel-entry-init.h`; otherwise empty.
- Dependencies/integration/risk: assembler-only, platform must provide the macro. Risk is missing/incorrect platform implementation causing early boot address-space failure.
