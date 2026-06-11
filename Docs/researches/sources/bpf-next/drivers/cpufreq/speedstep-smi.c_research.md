# Research: sources/bpf-next/drivers/cpufreq/speedstep-smi.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/speedstep-smi.c`
Purpose: cpufreq driver for Intel IST/SMI-based SpeedStep control, again with only two states but using BIOS SMI entrypoints rather than chipset registers. Important symbols: module params `smi_port`, `smi_cmd`, `smi_sig`; `speedstep_smi_ownership()`, `speedstep_smi_get_freqs()`, `speedstep_set_state()`, `speedstep_cpu_init()`, and `speedstep_driver`; it consumes `ist_info` from `asm/ist.h`. Integration/risk: depends on `speedstep-lib` for fallback frequency detection and on firmware-provided SMI plumbing, with inline asm `out`-triggered SMI calls and retry loops for DMA contention, so firmware variance and unsafe SMI behavior are the dominant risks. Study note: the init path shows a classic pattern of “probe firmware interface, optionally override via module params, then register generic cpufreq tables.”
