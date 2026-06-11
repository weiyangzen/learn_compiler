# Research: sources/bpf-next/arch/arm/nwfpe/fpsr.h

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/fpsr.h`
Purpose: definitions for FPSR/FPCR bit layout used by the emulator. Important symbols: `FPSR`, `FPCR`, trap enable bits (`BIT_IXE` etc.), cumulative exception bits (`BIT_IXC` etc.), control bits like `BIT_AC`/`BIT_EP`, and control-register masks. Dependencies/integration: consumed across compare/exception/init paths, especially `float_raise()` and `resetFPA11()`. Risks/study notes: comments document the architectural byte layout; trap-enable vs cumulative-flag distinctions matter for correct signal behavior.
