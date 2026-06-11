# Research: sources/bpf-next/arch/alpha/kernel/sys_wildfire.c

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_wildfire.c`
- Purpose: Wildfire platform support for IRQ setup and PCI IRQ mapping, installed through `wildfire_mv`.
- Important symbols/config: `cached_irq_mask[]` tracks enabled IRQs per PCA/QBB block; `wildfire_update_irq_hw()` computes QBB/PCA from encoded IRQ numbers and writes PCA enable registers; `wildfire_init_irq_per_pca()` registers per-PCA IRQ ranges; `wildfire_map_irq()` uses `COMMON_TABLE_LOOKUP` plus hose-derived QBB/PCA biasing.
- Dependencies/integration/risk: depends on `core_wildfire` topology macros like `WILDFIRE_PCA_EXISTS`; legacy ISA init is mixed into a much larger encoded IRQ space; risks include many hard-coded slot/line assumptions, partial/disabled code paths under `#if 0`, and visible comment drift in the IRQ summary block.
