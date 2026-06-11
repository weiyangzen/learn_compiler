# Research: sources/bpf-next/sound/soc/sof/imx/imx9.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/imx/imx9.c`
- Purpose: i.MX95 SOF DT driver using SCMI LMM control instead of older SCU paths.
- Important symbols: `imx95_dai[]`, `imx95_chip_probe()`, `imx95_core_kick()`, `imx95_core_shutdown()`, `imx95_chip_info`, OF match/driver.
- Dependencies: `linux/firmware/imx/sm.h`, shared i.MX common backend/macros.
- Integration role: sets M7 reset vector from the SRAM resource, boots/shuts down the firmware processor via SCMI operations, and provides a minimal single-DAI platform descriptor.
- Risks/study notes: only SRAM is mapped in `imx95_memory_regions`; unlike i.MX8 entries, `ipc_info.has_panic_code` is not set here in the visible code.
