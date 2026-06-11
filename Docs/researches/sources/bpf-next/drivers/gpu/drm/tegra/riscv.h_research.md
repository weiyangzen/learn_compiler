# Research: sources/bpf-next/drivers/gpu/drm/tegra/riscv.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/riscv.h`
- Purpose: shared RISC-V boot descriptor/state structs and helper declarations.
- Important symbols: `struct tegra_drm_riscv_descriptor`, `struct tegra_drm_riscv`, and the two helper prototypes.
- Dependencies/integration: used by NVDEC’s Tegra234 path.
- Risks/study notes: struct includes `code_size`/`data_size`, but visible code never populates or consumes them; current contract is effectively offset-only.
