# Research: sources/bpf-next/drivers/soc/dove/pmu.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/dove/pmu.c`
- Purpose: Marvell Dove PMU driver implementing reset-controller support, generic power domains, and a chained IRQ controller for PMU events.
- Important symbols: `struct pmu_data` owns shared MMIO/IRQ/reset state; `pmu_reset_*()` exports reset bits in `PMC_SW_RST`; `pmu_domain_power_on/off()` implement the old Dove power sequencing; `dove_init_pmu_irq()` builds a linear IRQ domain and generic chip; `dove_init_pmu()` parses DT domains and registers genpd providers.
- Dependencies/integration: depends on DT node `marvell,dove-pmu`, generic PM domain APIs, generic IRQ-chip/domain infrastructure, optional `CONFIG_RESET_CONTROLLER`, and legacy init entry `dove_init_pmu_legacy()` for non-DT setup.
- Risks: comment explicitly notes PMU interrupt clear is not race-free because `PMC_IRQ_CAUSE` is RW rather than RW0C; many allocations are permanent `kzalloc_obj()` with no visible teardown on DT init path; domain registration tolerates partial failures and keeps going.
- Study notes: DT parsing of `resets` is done manually so power-domain setup still works when reset-controller support is not built.
