# Research: sources/bpf-next/arch/arm64/hyperv/mshyperv.c

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/hyperv/mshyperv.c`
- Purpose: Hyper-V environment detection and early init for arm64 guests, including guest ID setup, feature discovery, common init, and CPU hotplug hookup.
- Important symbols/config: `hyperv_detect_via_acpi`, `hyperv_detect_via_smccc`, `hyperv_init` as `early_initcall`, `hv_get_hypervisor_version`, `hv_is_hyperv_initialized`, `hyperv_initialized`. Dependencies include ACPI FADT hypervisor ID, SMCCC UUID probing, and shared Hyper-V common code (`hv_common_init`, `ms_hyperv_*`). Risks/study notes: detection is deliberately non-fatal and returns success in non-Hyper-V environments; feature fields are read from VP registers and copied into global `ms_hyperv`, so ordering and one-time init matter.
