# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/Kconfig

Source group: `group-002454-c8582159cdf7`
Grouped report: `Docs/researches/groups/group-002454-c8582159cdf7_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/Kconfig`
Purpose: Kconfig surface for Freescale Frame Manager support and a specific DPAA erratum workaround.

Important symbols/configuration:
- `config FSL_FMAN` builds the Frame Manager stack as a tristate, gated by `FSL_SOC || ARCH_LAYERSCAPE || COMPILE_TEST`.
- It selects `GENERIC_ALLOCATOR`, `PHYLINK`, `PCS_LYNX`, and `CRC32`, which signals expected runtime/link-management and checksum dependencies.
- `config DPAA_ERRATUM_A050385` is a hidden boolean tied to `ARM64 && FSL_DPAA`, default `y`.

Integration role:
- This file controls whether the `fman` objects in the sibling `Makefile` are built.
- The erratum entry documents software constraints around DMA alignment and SG fragment sizes to avoid FMAN stalls.

Risks:
- The erratum description implies subtle data-path constraints; code touching FMAN buffer layout must preserve those alignment guarantees.
- Because `DPAA_ERRATUM_A050385` has no prompt, policy changes here are effectively build-system defaults rather than user-facing options.

Study notes:
- The help text is highly relevant for understanding later buffer-alignment code in FMAN data paths, even though no implementation is shown here.
- This file is configuration-only; behavior details must be traced in FMAN source files not included in this work item.
