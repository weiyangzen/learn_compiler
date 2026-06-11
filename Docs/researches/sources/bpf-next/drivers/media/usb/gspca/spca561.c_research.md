# Research: sources/bpf-next/drivers/media/usb/gspca/spca561.c

Source group: `group-002261-0bf894ef8fa8`
Grouped report: `Docs/researches/groups/group-002261-0bf894ef8fa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/spca561.c`
- Purpose: GSPCA subdriver for Sunplus SPCA561 webcams, with separate logic for chip revisions `Rev012A` and `Rev072A`.
- Important symbols: `struct sd` stores revision, clustered controls, and autogain state; `sif_012a_mode` / `sif_072a_mode` describe per-revision pixel formats; the large `rev72a_*`, `spca561_161rev12A_*`, and `Pb100_*` tables are the effective hardware bring-up scripts.
- Dependencies/integration: built on `gspca.h`, V4L2 controls, USB vendor control messages, and optional `CONFIG_INPUT` shutter-button reporting; `sd_desc_12a` and `sd_desc_72a` register different init/start/control paths with the common gspca core.
- Risks: heavy use of magic register sequences, partial error handling in low-level USB/I2C helpers, revision-specific packet header sizes in `sd_pkt_scan`, and autogain implemented only for `Rev072A`.
- Study notes: `sd_config` actively verifies vendor/product IDs by reading device registers; `do_autogain` is the main adaptive algorithm, deriving luma from sensor averages and rewriting exposure/gain; `setwhite()` doubles as hue/contrast handling depending on revision.
