# Research: sources/bpf-next/drivers/xen/xen-acpi-processor.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/xen-acpi-processor.c`
- Purpose: uploads ACPI C-state and P-state metadata from Linux to the Xen hypervisor so Xen can manage processor power data coherently.
- Important symbols/configuration: module parameter `off` disables the hypercall side; bitmaps `acpi_ids_done`, `acpi_id_present`, `acpi_id_cst_present` track which ACPI CPU IDs exist and were uploaded; `acpi_psd` caches `_PSD` dependency data.
- Dependencies/integration: deeply coupled to ACPI processor internals, per-CPU `processors`, Xen platform op `XENPF_set_processor_pminfo`, syscore resume hooks, and CPU topology discovery via `XENPF_get_cpuinfo`.
- Risks: this code exists largely to compensate for mismatches between Xen vCPU visibility and firmware CPU namespace. It must synthesize or preserve ACPI data across hotplug/resume, and several paths tolerate partially broken ACPI tables. The upload logic is best-effort and mixes direct processor objects with namespace scans.
- Study notes: `push_cxx_to_hypervisor()` and `push_pxx_to_hypervisor()` are the main translators from ACPI structures to Xen ABI structs. `check_acpi_ids()` is worth studying because it scans firmware namespace to upload PM data even for CPUs that Linux did not enumerate normally.
