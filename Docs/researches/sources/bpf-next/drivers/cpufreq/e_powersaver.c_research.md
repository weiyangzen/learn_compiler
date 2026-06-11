# Research: sources/bpf-next/drivers/cpufreq/e_powersaver.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/e_powersaver.c`
- Purpose: x86 driver for VIA C7 Enhanced PowerSaver using MSR-based multiplier/voltage control.
- Important symbols: `struct eps_cpu_data`, module params `freq_failsafe_off`, `voltage_failsafe_off`, `set_max_voltage`, optional ACPI limit handling, `eps_set_state()`, `eps_target()`, `eps_cpu_init()`.
- Hardware path: reads current/max/min multiplier and voltage from MSRs, builds a freq table, and writes `MSR_IA32_PERF_CTL` for transitions after waiting for busy bits in `MSR_IA32_PERF_STATUS`.
- Dependencies: x86 MSR/TSC/cpu-id helpers, optional ACPI processor performance API, cpufreq generic frequency table verify.
- Integration role: standalone CPU-specific cpufreq driver with its own synthesized frequency table and module init/exit registration.
- Risks: hardware-facing and safety-sensitive. Busy-wait loops time out to `-ENODEV`; module params allow disabling sanity checks and overriding max voltage, which can weaken built-in safety assumptions.
- Study notes: most complexity is in `eps_cpu_init()`, which validates chip model/brand, enabled feature state, voltage/frequency sanity, optional ACPI BIOS limits, and then constructs the table.
