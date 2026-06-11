# Research: sources/bpf-next/arch/sparc/kernel/sstate.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sstate.c`
- Purpose: reports guest soft-state transitions to the sun4v hypervisor during boot, reboot, halt, poweroff, and panic.
- Important symbols: `do_set_sstate()`, `hv_supports_soft_state`, message strings aligned to 32 bytes, reboot/panic notifier blocks, `sstate_init()`, `sstate_running()`.
- Dependencies: `sun4v_hvapi_register()`, `sun4v_mach_set_soft_state()`, `prom_sun4v_guest_soft_state()`, reboot notifier chain, panic notifier list.
- Integration/risk/study: only active when `tlb_type == hypervisor`; early `core_initcall` registers support and emits `"Linux booting"`, later `late_initcall` transitions to `"Linux running"`.
