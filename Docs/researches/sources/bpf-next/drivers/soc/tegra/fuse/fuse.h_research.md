# Research: sources/bpf-next/drivers/soc/tegra/fuse/fuse.h

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/fuse.h`
Purpose: private header defining the fuse driver’s core data structures and cross-file interfaces.

Important symbols/configuration:
- `struct tegra_fuse_info`: low-level read function plus fuse space size/spare base.
- `struct tegra_fuse_soc`: per-SoC hooks and NVMEM metadata (`cells`, `lookups`, `keepouts`, sysfs group, `clk_suspend_on`).
- `struct tegra_fuse`: singleton runtime state, including MMIO base, clock/reset, early/runtime read hooks, SoC descriptor, and Tegra20 APBDMA fields.
- Declarations for APBMISC helpers, early fuse accessors, revision helpers, speedo init functions, and exported `tegra*_fuse_soc` objects.

Dependencies:
- Linux DMAEngine types, NVMEM structs, attribute groups, `struct tegra_sku_info` from public Tegra fuse headers.

Integration role:
- Defines the contract between the generic fuse core, SoC-specific fuse backends, and speedo logic.

Risks:
- The design assumes a single active `struct tegra_fuse`; no isolation for multiple controllers.
- `clk_suspend_on` is a subtle policy bit that affects system suspend behavior outside this header.

Study notes:
- This header is the quickest way to understand how the fuse subsystem is partitioned across files.
