# Research: sources/bpf-next/include/linux/stmmac.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/stmmac.h`
- Purpose / key symbols / deps: platform-data/configuration contract for the Synopsys STMMAC Ethernet driver family. Defines queue limits, offload/CSR clock constants, AXI/DMA/queue config structs, address customization struct, core-type enum, many feature flags, and the large `plat_stmmacenet_data` with clocks, resets, phylink/PCS hooks, queue scheduling, timestamping, and board-specific callbacks.
- Integration / risks / study notes: this header is the glue layer between SoC/platform code and the generic stmmac driver. Risks are high because many fields are optional, version-specific, or mutually constraining: PHY-interface semantics are carefully documented, DMA/AXI burst knobs affect hardware behavior, and mis-set flags/clocks/reset hooks can silently break link, timestamp, or power-management behavior.
