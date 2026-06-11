# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/efuse_be.c

Source group: `group-002892-78c708595cff`
Grouped report: `Docs/researches/groups/group-002892-78c708595cff_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/efuse_be.c`
- Purpose: BE-generation efuse implementation. Compared with AX, it has different power sequencing, 4-byte aligned DDV reads, a richer logical block parser, and BE-specific secure-boot/ECV extraction.
- Important symbols/configuration:
  - Power/state helpers: `rtw89_enable_efuse_pwr_cut_ddv_be()`, `rtw89_disable_efuse_pwr_cut_ddv_be()`, `rtw89_cnv_efuse_state_be()`.
  - Physical read backends:
    - `rtw89_dump_physical_efuse_map_ddv_be()` reads aligned 32-bit chunks through `R_BE_EFUSE_CTRL` and `R_BE_EFUSE_CTRL_1_V1`.
    - `rtw89_dump_physical_efuse_map_dav_be()` mirrors the XTAL SI DAV flow.
  - Logical parser: `rtw89_eeprom_parser_be()` supports multiple efuse pages/blocks via `struct rtw89_efuse_block_cfg`, with distinct header formats for normal pages and ADIE (`DAV`) blocks.
  - Public BE entry points: `rtw89_parse_efuse_map_be()`, `rtw89_parse_phycap_map_be()`, `rtw89_efuse_read_fw_secure_be()`, `rtw89_efuse_read_ecv_be()`.
  - Secure boot specifics: `get_sb_cryp_sel_idx()` decodes the mirrored/inverted selector encoding, then `sb_sel_mgn[]` maps it to a management value stored in `rtwdev->fw.sec.sb_sel_mgn`.
- Dependencies/integration:
  - Uses chip-provided `efuse_blocks[]` metadata and `chip->ops->read_efuse()`/`read_phycap()` to hand off parsed logical blocks.
  - Chooses which HCI digital block to parse based on `rtwdev->hci.type` (`USB` vs `PCIE/SDIO`), then always parses `RTW89_EFUSE_BLOCK_RF`.
  - Writes device characterization into `rtwdev->efuse.valid`, `rtwdev->hal.cv`, and `rtwdev->fw.sec`.
- Risks:
  - `rtw89_dump_physical_efuse_map_ddv_be()` also returns early on poll failure without disabling efuse power-cut mode.
  - `rtw89_dump_physical_efuse_map_be()` switches efuse state to active before reading and back to idle after success, but early returns on backend failure skip the final `rtw89_cnv_efuse_state_be(..., true)`.
  - `rtw89_parse_efuse_map_be()` only parses two logical blocks in the visible code; if future chips require more blocks, omissions must be added explicitly.
  - `get_sb_cryp_sel_idx()` is strict about mirrored bit patterns; unexpected encodings silently leave secure-boot state unset.
- Study notes:
  - BE’s parser is materially different from AX: it is block-based rather than “single full logical map” based, and page/offset extraction comes from packed header fields.
  - The most useful functions for understanding BE flow are `rtw89_parse_efuse_map_be()`, `rtw89_eeprom_parser_be()`, and `rtw89_efuse_read_fw_secure_be()`.
