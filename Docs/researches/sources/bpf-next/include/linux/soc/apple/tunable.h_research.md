# Research: sources/bpf-next/include/linux/soc/apple/tunable.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/apple/tunable.h`
- Purpose: representation and application API for boot-stage-provided Apple hardware tunables.
- Important symbols: flexible-array `struct apple_tunable` with counted `[offset, mask, value]` tuples; `devm_apple_tunable_parse()` and `apple_tunable_apply()`.
- Dependencies/integration: parsing is DT-driven and resource-bounded via `struct resource *res`; application writes masked MMIO updates against a mapped register range.
- Risks/study notes: this is effectively a data-driven MMIO patch mechanism, so bounds checking and trust in boot-provided data matter. `__counted_by(sz)` makes the array length part of the ABI contract.
