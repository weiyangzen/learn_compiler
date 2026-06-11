# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt.h

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt.h`
- Purpose: minimal public header for the RTL8852BT chip variant.
- Important symbols: `RF_PATH_NUM_8852BT`, `BB_PATH_NUM_8852BT`, `extern const struct rtw89_chip_info rtw8852bt_chip_info`.
- Dependencies: `core.h`.
- Integration role: gives other compilation units access to the chip descriptor and path-count constants without exposing implementation details.
- Risks: low by itself; correctness depends on staying aligned with the implementation’s actual path assumptions.
- Study notes: this is the variant-identification header used by bus wrappers and RFK code.
