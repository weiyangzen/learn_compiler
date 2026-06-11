# Research: sources/bpf-next/drivers/perf/arm_cspmu/nvidia_cspmu.c

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_cspmu/nvidia_cspmu.c`
- Purpose: NVIDIA-specific backend for CoreSight architecture PMUs, supplying large event catalogs, sysfs format variants, custom filter semantics, PMU naming, and extra validation for NVIDIA uncore blocks.
- Important symbols/configuration: `struct nv_cspmu_ctx`; many filter masks/defaults for SCF/MCF/UCF/PCIe/NVLink variants; event/format attribute tables; special handlers such as `ucf_pmu_event_filter()`, `pcie_v2_pmu_validate_event()`, and PCIe target address-filter management (`pcie_tgt_*` structs/functions). Matching is data-driven through `nv_cspmu_match[]`.
- Dependencies/integration: extends generic `arm_cspmu` via `arm_cspmu_impl_register()`, optionally queries associated ACPI devices for `instance_id`, and for PCIe target PMUs maps additional device memory resources to program address-filter blocks outside the standard PMU register window.
- Risks/constraints: several PMUs impose shared filter state across counters/groups; PCIe-v2 treats RP mask and BDF filtering as mutually exclusive and globally constrained; PCIe target address filters have finite shared slots with refcounting, so slot leaks or reset mismatches would be damaging; default “generic” NVIDIA PMU path accepts broad filter masks.
- Study notes: this is effectively a table-driven family of mini-backends under one module. The most nontrivial logic is PCIe target external address-filter programming and validation around shared BDF/address filter hardware.
