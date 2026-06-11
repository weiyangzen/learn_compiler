# Research: sources/bpf-next/drivers/memory/tegra/tegra124.c

Source group: `group-002276-63dc7a39f964`
Grouped report: `Docs/researches/groups/group-002276-63dc7a39f964_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra124.c`
Purpose: SoC data file for Tegra124/Tegra132 memory controller support. It is mostly declarative: memory clients, SMMU software groups, reset lines, ICC behavior, interrupt masks, and final `tegra_mc_soc` descriptors.

Important symbols/configuration:
- `tegra124_mc_clients[]`: per-memory-client table with client ID, name, SWGROUP, SMMU enable bit, latency allowance register/field, and default LA value.
- `tegra124_swgroups[]`, `tegra124_group_drm[]`, `tegra124_groups[]`: SMMU grouping metadata, including a DRM group spanning `DC/DCB/VIC`.
- `tegra124_mc_resets[]`: reset line definitions built via `TEGRA124_MC_RESET(...)`.
- `tegra124_mc_icc_*()`: ICC translation/aggregation/set hooks. Isochronous tags are assigned to `DC/DCB/PTC/VI`; ISO peak BW gets scaled by 400%.
- `tegra124_mc_soc` and `tegra132_mc_soc`: final SoC descriptors selected by `CONFIG_ARCH_TEGRA_124_SOC` / `CONFIG_ARCH_TEGRA_132_SOC`.

Dependencies:
- `mc.h` for shared Tegra MC/SMMU structures, common reset ops, IRQ handlers, register layouts, ICC helpers.
- `dt-bindings/memory/tegra124-mc.h` for reset/software-group IDs.
- Linux ICC core and OF phandle translation APIs.

Integration role:
- Supplies platform-specific tables consumed by the common Tegra MC driver. The common code uses these tables to expose MC clients to IOMMU/ICC code, program latency allowances, and manage resets/interrupt decoding.

Risks:
- This file is table-heavy; wrong register offsets, default LA values, or SWGROUP mappings would silently misconfigure arbitration/SMMU routing.
- `tegra124_mc_icc_set()` is a stub with `TODO: program PTSA`, so ICC requests only aggregate metadata today and do not actively tune PTSA hardware here.
- `tegra124_mc_of_icc_xlate_extended()` indexes `mc->soc->clients[idx]` after finding a node with matching `node->id == idx`; that assumes ICC node IDs line up with array indexing in the surrounding common code.

Study notes:
- Read this alongside `mc.h` and common Tegra MC probe code to see how client arrays become ICC nodes.
- The client table shows the hardware split between SMMU enable bits (`regs.smmu`) and latency allowance programming (`regs.la`), which is the core abstraction reused across older Tegra parts.
