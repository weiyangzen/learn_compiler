# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/def.h

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/def.h`
- Purpose: compact shared constants header for queue selectors, channel-offset enums, chip ID bits, and descriptor rate codes.
- Important symbols: `HAL_PRIME_CHNL_OFFSET_*`, `RX_MPDU_QUEUE`, `CHIP_8723B`, `NORMAL_CHIP`, `CHIP_VENDOR_SMIC`, `EXT_VENDOR_ID`; `enum rtl_desc_qsel`; `enum rtl_desc8723e_rate` for CCK/OFDM/MCS rates.
- Dependencies: kernel `BIT()` macro; consumers include PHY/DM/HW code for rate/power/channel decisions.
- Integration role: provides cross-module symbolic values for descriptor programming and chip-version detection.
- Risks/study notes: the rate enum name still says `8723e` although this directory is `8723be`, which suggests code reuse across close chip families and is worth keeping in mind while tracing descriptor/rate logic.
