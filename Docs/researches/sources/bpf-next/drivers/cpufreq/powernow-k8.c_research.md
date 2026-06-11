# Research: sources/bpf-next/drivers/cpufreq/powernow-k8.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/powernow-k8.c`
- Purpose: AMD Athlon64/Opteron cpufreq driver supporting both ACPI `_PSS` and deprecated PSB/PST firmware tables. Central per-policy state lives in `struct powernow_k8_data`, exposed through per-CPU `powernow_data`.
- Mechanisms: transition logic is explicit 3-phase FID/VID sequencing: `core_voltage_pre_transition()`, `core_frequency_transition()`, `core_voltage_post_transition()`, all built on `write_new_fid()`, `write_new_vid()`, and status polling of `MSR_FIDVID_STATUS`. Init prefers ACPI (`powernow_k8_cpu_init_acpi()`), falls back to BIOS PSB scanning (`find_psb_table()`), and serializes transitions with `fidvid_mutex`.
- Risks/study notes: correctness depends on BIOS/ACPI tables matching hardware voltage/frequency constraints; the code contains extensive sanity checks but still directly manipulates MSRs. The split between per-core policy data, core topology sharing, and ACPI-vs-PSB behavior is the main structure to study.
