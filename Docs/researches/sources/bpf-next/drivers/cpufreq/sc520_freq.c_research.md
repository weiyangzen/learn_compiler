# Research: sources/bpf-next/drivers/cpufreq/sc520_freq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/sc520_freq.c`
- Purpose: minimal cpufreq driver for AMD Elan sc520, exposing only 100 MHz and 133 MHz via a tiny static table.
- Mechanisms: init checks x86 vendor/family/model and ioremaps the MMCR CPUCTL register. `sc520_freq_get_cpu_frequency()` decodes the low two bits of CPUCTL; `sc520_freq_target()` updates those bits with interrupts disabled.
- Risks/study notes: there is no voltage handling, topology logic, or dynamic discovery. The code assumes the default MMCR base and direct register semantics; unexpected CPUCTL values are only logged.
