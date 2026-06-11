# Research: sources/bpf-next/drivers/ata/sata_gemini.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/sata_gemini.c`
- Purpose: control-plane driver for the Cortina Gemini SATA bridge/mux that sits between Gemini ATA controllers and optional SATA PHY bridges.
- Key symbols/config: `struct sata_gemini` stores mux mode, clock handles, and whether IDE pins / SATA bridge are enabled; global singleton `sg_singleton` is exported to other drivers; muxing is configured through syscon register `GEMINI_GLOBAL_MISC_CTRL` using `GEMINI_IDE_IOMUX_*`; `gemini_sata_start_bridge()` enables the relevant PCLK and waits for PHY ready via bridge control/status registers.
- Dependencies/integration: OF platform driver, `syscon`/`regmap`, pinctrl state `"ide"`, common clock framework, and exported symbols for sibling ATA driver(s) using this bridge.
- Risks/study notes: singleton design means only one bridge instance is supported; bridge availability depends on DT booleans and mux mode legality; starting a bridge leaves clocks running only if PHY came up successfully.
