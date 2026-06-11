# Research: sources/bpf-next/tools/power/cpupower/debug/kernel/cpufreq-test_tsc.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/debug/kernel/cpufreq-test_tsc.c`
Purpose: kernel test module checking whether TSC-based delays remain consistent across cpufreq transitions by comparing against the ACPI PM timer.

Important symbols/configuration: `read_pmtmr()` triple-reads the PM timer to avoid chipset anomalies; module init locates the PM timer via FADT, loops with `mdelay(100)`, logs `diff_pmtmr` and `diff_tsc`, then returns `-ENODEV` intentionally.

Dependencies: kernel ACPI globals/FADT, `rdtsc`, x86 I/O access.

Integration role: diagnostic module for kernel developers investigating cpufreq notifier/TSC issues.

Risks/study notes: intentionally never stays loaded; only meaningful on ACPI-enabled x86 with TSC clock source expectations; heavy reliance on old ACPI internals and timing assumptions.
