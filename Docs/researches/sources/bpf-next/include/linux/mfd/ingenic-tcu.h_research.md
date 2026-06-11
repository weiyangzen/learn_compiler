# Research: sources/bpf-next/include/linux/mfd/ingenic-tcu.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/ingenic-tcu.h`
Purpose: shared register definitions for the Ingenic JZ47xx timer/counter unit and watchdog. Important symbols: global register offsets for watchdog, timer enable/status/mask blocks, OST registers, per-channel base registers, TCSR clock/prescale masks, PWM mode bits, watchdog enable bit, and channel-stride helper macros (`TCU_REG_TDFRc(c)` etc.). Dependencies/integration: standalone header for timer, clockevent, PWM, and watchdog users of the TCU MFD. Risks/study notes: TCSR fields mix generic clock selection and PWM-specific semantics, so feature drivers must mask reserved bits (`TCU_TCSR_RESERVED_BITS`) before writing. Channel helper macros assume linear 0x10 spacing from channel 0 only.
