# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sdio.h

Source group: `group-002830-b0bacd413b73`
Grouped report: `Docs/researches/groups/group-002830-b0bacd413b73_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sdio.h`
- **Purpose:** SDIO-specific ABI surface for the mwifiex core: firmware names, register/bit constants, aggregation macros, bus-private structs, and a few inline completion helpers.
- **Important symbols/configuration:** Firmware image names (`SD8786_DEFAULT_FW_NAME` etc.); transport constants such as `MWIFIEX_SDIO_BLOCK_SIZE` consumers, `CMD53_NEW_MODE`, `CMD_PORT_SLCT`, host/card interrupt bits; register layout struct `mwifiex_sdio_card_reg`; runtime state structs `sdio_mmc_card`, `mwifiex_sdio_device`, `mwifiex_sdio_mpa_tx`, `mwifiex_sdio_mpa_rx`.
- **Dependencies:** Pulls in Linux MMC/SDIO headers plus `main.h`; macros and structs are consumed heavily by `sdio.c`, while the adapter-level callbacks in `sdio_ops` rely on `mwifiex_sdio_cmdrsp_complete()` / `mwifiex_sdio_event_complete()` here.
- **Integration role:** Serves as the shared contract between static chip tables and the runtime SDIO implementation. The card/device structs let probe-time capabilities flow into the generic adapter, and the aggregation macros encode the bus packet layout assumptions used by both TX and RX paths.
- **Risks:** Macro-heavy aggregation helpers have side effects and rely on callers to supply sane lengths/ports. Port-limit helpers behave differently for “new mode” vs legacy mode and are easy to break with off-by-one changes. `func1_spec_reg_table` size is fixed at 13, so chip tables must remain consistent with `func1_spec_reg_num`.
- **Study notes:** Read this before `sdio.c`; it explains most “magic numbers.” The key mental model is: per-chip `mwifiex_sdio_card_reg` + per-device `mwifiex_sdio_device` populate `sdio_mmc_card`, and the MPA macros drive the packet coalescing logic.
