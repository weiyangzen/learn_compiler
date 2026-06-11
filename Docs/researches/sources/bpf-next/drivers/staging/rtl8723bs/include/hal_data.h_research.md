# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_data.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_data.h`
- Purpose: defines the main per-adapter HAL state (`struct hal_com_data`) plus DM, RF-path, Tx-power, SDIO FIFO, coexistence, and register-cache state.
- Important symbols: `struct dm_priv`, `struct hal_com_data`, `GET_HAL_DATA`, fields like `VersionID`, firmware versions, channel/BW state, power tables, `PHYRegDef`, `RfRegChnlVal`, SDIO free-page/OQT counters, and `odmpriv`.
- Dependencies/integration: all chip/interface-specific code reads or mutates this structure; it is the shared state backbone between init, PHY, xmit/recv, power, and BT coexistence code.
- Risks/study notes: the structure is monolithic and highly stateful, with many cached hardware values and configuration tables; subtle init-order bugs are plausible because fields from many subsystems are populated incrementally across different files.
