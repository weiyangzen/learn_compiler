# Research: sources/bpf-next/drivers/cpufreq/speedstep-ich.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/speedstep-ich.c`
Purpose: legacy Intel SpeedStep driver for mobile chipsets with ICH-M southbridge control registers, exposing only two states (`SPEEDSTEP_HIGH`/`LOW`). Important symbols: `speedstep_chipset_dev`, `pmbase`, `speedstep_find_register()`, `speedstep_set_state()`, `speedstep_detect_chipset()`, `speedstep_cpu_init()`, and the `speedstep_driver`; it uses PCI config space plus raw I/O port access around PMBASE offsets. Integration/risk: depends on `speedstep-lib` for CPU detection/frequency discovery, runs transitions on a chosen online CPU with `smp_call_function_single()`, and has chipset/hostbridge quirks to avoid known lockups, so wrong PCI matches or unsafe port writes are the key risk surface. Study note: compare with `speedstep-smi.c` to see the same two-state policy implemented through chipset MMIO/PIO instead of BIOS SMI calls.
