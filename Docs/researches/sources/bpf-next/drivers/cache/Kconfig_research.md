# Research: sources/bpf-next/drivers/cache/Kconfig

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/cache/Kconfig`
Purpose: Kconfig surface for cache-maintenance drivers split into DMA noncoherency support and memory-hotplug style cache flushing support.

Important symbols/configuration: top-level booleans `CACHEMAINT_FOR_DMA` and `CACHEMAINT_FOR_HOTPLUG`; selectable drivers are `AX45MP_L2_CACHE`, `SIFIVE_CCACHE`, `STARFIVE_STARLINK_CACHE`, and `HISI_SOC_HHA`. Several entries select RISC-V cache-maintenance support symbols such as `RISCV_NONSTANDARD_CACHE_OPS` and `RISCV_DMA_NONCOHERENT`.

Dependencies: architecture-gated. DMA support is RISC-V-only; `STARFIVE_STARLINK_CACHE` also requires `64BIT`; `HISI_SOC_HHA` is `(ARM64 && ACPI) || COMPILE_TEST` and depends on `GENERIC_CPU_CACHE_MAINTENANCE` via the hotplug menu.

Integration role: controls which source files in `drivers/cache/Makefile` build and which arch/framework hooks become active.

Risks: symbol selection matters semantically, not just for build. For example, selecting `RISCV_NONSTANDARD_CACHE_OPS` opts into software-managed cache ops paths; enabling `HISI_SOC_HHA` without the broader cache coherency framework would be invalid.

Study notes: this file is the dependency map for the cache drivers below. Read it together with `drivers/cache/Makefile` to see which objects are architecture- or feature-gated.
