# Research: sources/bpf-next/arch/mips/dec/prom/identify.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/prom/identify.c`
Purpose: identifies the DEC machine model and initializes essential platform address globals very early. Key symbols: `dec_system_strings`, `get_system_type()`, `dec_rtc_base`, `prom_init_kn01/kn230/kn02/kn02xa/kn03`, `prom_identify_arch()`. Dependencies/integration: consumes DEC PROM env/sysid helpers, sets `mips_machtype`, `dec_kn_slot_base/size`, `dec_tc_bus`, `ioasic_base`, `dec_rtc_base`, and even distinguishes DS5900 from DS5000/2X0 using `ioasic_read(IO_REG_SIR)`. Risks/study: unknown systems fall back to `MACH_DSUNKNOWN`; initialization order matters because later RTC/platform/IRQ code depends on these globals.
