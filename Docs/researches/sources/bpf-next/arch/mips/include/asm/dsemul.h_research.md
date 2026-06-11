# Research: sources/bpf-next/arch/mips/include/asm/dsemul.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dsemul.h`
- Purpose: API for branch-delay-slot emulation frames, mainly for emulated FP branch behavior.
- Important symbols/config: `BREAK_MATH()`, `BD_EMUFRAME_NONE`, `mips_dsemul()`, `do_dsemulret()`, thread/mm cleanup and rollback helpers, with `CONFIG_MIPS_FP_SUPPORT` stubs when disabled.
- Dependencies/integration/risk: depends on break encoding, instruction representation, `pt_regs`, task/mm structures. Risk is control-flow fragility: callers must pair emulation-frame lifecycle functions correctly, and behavior compiles out entirely without FP support.
