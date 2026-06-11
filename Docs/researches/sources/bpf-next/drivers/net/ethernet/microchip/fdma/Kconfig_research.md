# Research: sources/bpf-next/drivers/net/ethernet/microchip/fdma/Kconfig

Source group: `group-002589-3bb7bf3e4667`
Grouped report: `Docs/researches/groups/group-002589-3bb7bf3e4667_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/fdma/Kconfig`
- Purpose: Adds the `CONFIG_FDMA` build option for Microchip’s common Frame DMA support layer.
- Important symbols/config: `config FDMA` is a `bool`, visible as `"FDMA API"` only under `COMPILE_TEST`; help text positions it as shared infrastructure for “multiple Microchip switchcores.”
- Dependencies: Pure Kconfig metadata; actual object selection happens in the adjacent `Makefile`.
- Integration role: Gates whether the reusable FDMA helper library is built at all.
- Risks: No dependency constraints beyond `COMPILE_TEST` visibility are shown, so consumers must express their own `depends on/select` rules elsewhere.
- Study notes: This is infrastructure, not a driver entry. Its main value is documenting intended reuse scope.
