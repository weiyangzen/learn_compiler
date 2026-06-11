# Research: sources/bpf-next/arch/powerpc/include/asm/reg_8xx.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/reg_8xx.h`
- PowerPC 8xx add-on register header defining cache-control, debug, and special MSR-manipulation SPRs that are not part of the generic set.
- Important symbols are `SPRN_IC_*`/`SPRN_DC_*` for cache control, `SPRN_EIE`/`SPRN_EID`/`SPRN_NRI` for fast interrupt-state transitions, debug registers like `SPRN_LCTRL1/2`, and cache command/status bits such as `IDC_ENABLE`, `IDC_INVALL`, `DC_FLINE`, and `IDC_ENABLED`.
- It is consumed transitively from `reg.h`, so 8xx-specific low-level cache, debug, and exception code can share generic include paths.
- Risks/study notes: values overlap with other PPC families by design, so this header only makes sense under 8xx selection; command/status constants are very hardware-specific and easy to misuse without sequencing from implementation code.
