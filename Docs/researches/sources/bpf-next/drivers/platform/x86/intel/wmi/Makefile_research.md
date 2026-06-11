# Research: sources/bpf-next/drivers/platform/x86/intel/wmi/Makefile

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/wmi/Makefile`
Purpose: build glue for Intel WMI modules. Important configuration: maps `sbl-fw-update.o` into `intel-wmi-sbl-fw-update` and `thunderbolt.o` into `intel-wmi-thunderbolt`, each controlled by its corresponding Kconfig symbol. Integration role: standard Linux kbuild object aggregation with no runtime behavior. Study notes: module names here must stay aligned with Kconfig help text and `module_wmi_driver()` registrations.
