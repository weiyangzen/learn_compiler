# Research: sources/bpf-next/arch/mips/alchemy/common/setup.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/setup.c`
Purpose: generic Alchemy platform memory/setup path, including DMA-coherency policy and optional big-physical-address fixups for PCI windows.

Important symbols/configuration: `alchemy_dma_coherent()` encodes per-CPU DMA coherency quirks, notably early Au1200 rev 0 USB incompatibility; `plat_mem_setup()` sets loops-per-jiffy, toggles `Config[OD]` erratum workaround, calls `board_setup()`, and publishes IO/MEM resource ranges; `fixup_bigphys_addr()` remaps 32-bit PCI memory-window addresses into the 36-bit physical region when enabled.

Dependencies: MIPS CP0 config helpers, board-specific `board_setup()`, global `dma_default_coherent`, and Alchemy constants from `au1000.h`.

Integration role: shared architecture bring-up before board and device registration; the `CONFIG_MIPS_FIXUP_BIGPHYS_ADDR` helpers support mapping PCI memory correctly on affected systems.

Risks: coherency policy is CPU/revision-based and global; wrong CPU identification would change DMA behavior; `fixup_bigphys_addr()` assumes a specific PCI mem window range and only handles addresses below 4GB.

Study notes: this file is the central non-DT Alchemy “machine setup” entry and connects architecture quirks to later platform-device registration.
