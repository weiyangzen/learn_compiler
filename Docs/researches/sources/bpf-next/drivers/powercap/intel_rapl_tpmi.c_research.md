# Research: sources/bpf-next/drivers/powercap/intel_rapl_tpmi.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/powercap/intel_rapl_tpmi.c`
Purpose: TPMI-backed RAPL transport that parses MMIO-described domains, maps them into the common RAPL core, and creates package instances independent of CPU hotplug. Important symbols: `tpmi_rapl_package`, `rpi_tpmi[]`, `parse_one_domain()`, `rapl_check_unit_tpmi()`, `intel_rapl_tpmi_probe()`, and `tpmi_control_type`.

Dependencies/integration: depends on Intel TPMI auxiliary devices/resources, `readq`/`writeq` MMIO access, `powercap_register_control_type()`, and the common RAPL exported add/remove/PMU helpers. Risks/study notes: parser is strict about version, mandatory registers, domain size, and duplicate domain types; only package/system(memory)/DRAM domains are recognized; system/PSYS is only accepted for domain roots via `TPMI_RAPL_DOMAIN_INFO`; TPMI reuses common floor-frequency logic even though clamp bits may be unsupported, so failures are intentionally ignored.
