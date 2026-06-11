# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/efuse.c

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/efuse.c`
- Purpose: reads physical efuse contents, reconstructs the logical efuse map, and hands the parsed map to chip-specific decoding.
- Parsing model: efuse uses 1-byte or 2-byte headers plus per-word enable bits. Helpers/macros decode block index and logical offsets; `rtw_dump_logical_efuse_map()` walks the raw bytes and fills a `0xff`-initialized logical map.
- Hardware access: `rtw_dump_physical_efuse_map()` enables efuse access, switches to Wi-Fi bank, disables the 2.5V LDO via `chip->ops->cfg_ldo25()`, then reads every physical byte through `REG_EFUSE_CTRL` polling.
- Public API: `rtw_read8_physical_efuse()` performs single-byte physical reads with `read_poll_timeout`; `rtw_parse_efuse_map()` allocates maps, dumps physical data, reconstructs logical data, then calls `chip->ops->read_efuse()`.
- Dependencies: HCI register helpers, `rtw_chip_efuse_grant_on/off()`, chip ops, efuse sizing fields in `rtwdev->efuse`, and debug logging from `debug.h`.
- Risks: parser bounds-checks both physical and logical indices, but malformed efuse still returns `-EINVAL`; physical dump busy-loops up to 1,000,000 microsecond delays per byte on failure path; memory allocation failure aborts parsing early.
- Study notes: the split between generic map reconstruction and chip-specific semantic decoding (`read_efuse`) is the main architectural seam.
