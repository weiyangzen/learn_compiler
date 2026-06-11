# Research: sources/bpf-next/drivers/memory/tegra/tegra210.c

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra210.c`
- Purpose: SoC-description file for the Tegra210 memory controller and SMMU integration; it contains no control flow beyond static data wiring.
- Important symbols: `tegra210_mc_clients[]` enumerates MC clients with IDs, swgroups, SMMU bit locations, and latency-allowance registers/defaults; `tegra210_swgroups[]`, `tegra210_groups[]`, and `tegra210_smmu_soc` define SMMU topology; `tegra210_mc_resets[]` defines reset controls; `tegra210_mc_soc` is the final exported SoC descriptor.
- Dependencies: DT binding IDs from `dt-bindings/memory/tegra210-mc.h`; generic Tegra MC core from `mc.h`; common reset ops, IRQ handlers, MC ops, and register layouts come from other Tegra files.
- Integration role: generic Tegra MC code consumes `tegra210_mc_soc` to enumerate clients, configure SMMU ownership, apply interrupt masks, expose resets, and use common IRQ handlers/ops.
- Risks: client tables must stay sorted and numerically consistent with DT binding IDs and hardware register layout; incorrect `la.reg`/`shift`/`def` values silently misprogram QoS; some GPU SMMU bits are marked read-only, so generic code must respect that.
- Study notes: useful as a data dictionary for translating MC client IDs seen in fault logs into functional blocks; compare with Tegra30/Tegra234 files to see how the descriptor model evolved.
