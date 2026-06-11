# Research: sources/bpf-next/arch/m68k/apollo/config.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/apollo/config.c`
- Purpose: Apollo Domain platform configuration, model detection, timer IRQ service, RTC access, and reset/heartbeat hooks.
- Important symbols: global physical-address variables (`sio01_physaddr`, `rtc_physaddr`, etc.), `apollo_parse_bootinfo()`, `dn_setup_model()`, `config_apollo()`, `dn_sched_init()`, `dn_timer_int()`, `dn_dummy_hwclk()`, and `dn_dummy_reset()`.
- Dependencies: Apollo bootinfo tags, machine hooks, Apollo MMIO register mappings from `asm/apollohw.h`, and IRQ numbering.
- Integration role: selects model-specific peripheral base addresses, installs platform hooks, and zeroes the DMA translation table.
- Risks/study notes: several models are unsupported and call `panic()`. Reset is a dummy infinite loop after printing `"The end !"`. Timer/RTC code directly pokes raw register layouts with no abstraction or locking.
