# Research: sources/bpf-next/arch/sh/kernel/cpu/adc.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/adc.c`
Implements `adc_single(channel)` for the on-chip ADC and exports it. It programs `ADCSR`, polls `ADCSR_ADF`, clears status/start bits, and returns a 10-bit sample from `ADDRAH/ADDRAL`; risks are busy-waiting forever if hardware never completes and returning `-1` only for channels `>= 8`.
