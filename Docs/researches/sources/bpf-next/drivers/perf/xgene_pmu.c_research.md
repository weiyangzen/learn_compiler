# Research: sources/bpf-next/drivers/perf/xgene_pmu.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/perf/xgene_pmu.c`
- Purpose: AppliedMicro X-Gene SoC PMU driver covering multiple uncore-like blocks (L3C, IOB, MCB, MC) and multiple hardware generations.
- Important symbols/config: split between parent `struct xgene_pmu` (shared interrupt controller, active masks, hotplug CPU, ops table) and child `struct xgene_pmu_dev` (one perf PMU instance per block). Generation-specific `xgene_pmu_ops` abstract interrupt masking, 32-bit vs 64-bit counter access, and agent-mask programming.
- Event model: event IDs live in `config`; agent filters use `config1`, inverted before writing to PMU agent-mask registers. v1/v2 expose narrower formats plus agent masks; v3 exposes wider raw encodings and 64-bit counters with different event tables and interrupt masks.
- Integration role: platform probe selects version from OF/ACPI match data, maps shared PCP PMU registers and IRQ, discovers active sub-blocks from ACPI/FDT sideband registers, creates/registers child PMUs for each discovered block, and fans out shared interrupts to each child list.
- Dependencies: perf core, ACPI namespace walking and property parsing, OF child-node parsing, IRQ affinity migration through CPU hotplug, raw spinlock around shared interrupt handling, optional regmap/syscon only in probe helpers.
- Risks/study notes: group validation only enforces same-PMU membership, not counter-count limits, so oversubscription is handled later by add-time allocation. V3 disables agent-mask writes with no-op ops, so agent filtering semantics differ materially across versions. Probe sets up the hotplug state inside `xgene_pmu_probe()`, which is unusual because repeated probes share one global cpuhp state ID.
