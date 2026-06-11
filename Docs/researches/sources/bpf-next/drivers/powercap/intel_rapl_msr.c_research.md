# Research: sources/bpf-next/drivers/powercap/intel_rapl_msr.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/powercap/intel_rapl_msr.c`
Purpose: MSR-backed RAPL transport driver that binds CPU families to default behaviors, supplies register layouts/primitive masks, and hooks package add/remove to CPU hotplug. Important symbols: `rapl_msr_priv_intel`, `rapl_msr_priv_amd`, `rpi_msr[]`, family-specific `rapl_defaults_*`, `rapl_cpu_online()`, `rapl_cpu_down_prep()`, `rapl_msr_read_raw()`, `rapl_msr_write_raw()`, and `rapl_msr_probe()`.

Dependencies/integration: depends on `intel_rapl_common.c` exports, x86 CPU ID matching, MSR helpers (`rdmsrq_safe_on_cpu`, `wrmsrq_safe`), IOSF MBI for Atom floor-frequency control, `powercap_register_control_type()`, and dynamic CPUHP state registration. Risks/study notes: platform behavior is table-driven, so a wrong `rapl_defaults_*` mapping changes unit decoding, PL4 exposure, or PMU support; PMU direct reads bypass IPI and assume package-scoped readability; Intel and AMD share the same control type name but have sharply different register coverage.
