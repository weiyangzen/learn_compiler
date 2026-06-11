# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/efuse.c

Source group: `group-002892-78c708595cff`
Grouped report: `Docs/researches/groups/group-002892-78c708595cff_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/efuse.c`
- Purpose: AX-generation efuse/OTP support. It reads raw physical efuse, reconstructs logical maps, parses PHY capability data, reads efuse version, and derives secure-boot/MSS metadata from security bytes.
- Important symbols/configuration:
  - Bank/power helpers: `rtw89_switch_efuse_bank()` (RTL8852A-only WiFi/BT bank switch), `rtw89_enable_efuse_pwr_cut_ddv()`, `rtw89_disable_efuse_pwr_cut_ddv()`, `rtw89_enable_otp_burst_mode()`.
  - Physical dump backends:
    - `rtw89_dump_physical_efuse_map_ddv()` uses `R_AX_EFUSE_CTRL` polling.
    - `rtw89_dump_physical_efuse_map_dav()` uses XTAL SI register access.
    - `rtw89_dump_physical_efuse_map()` retries up to 5 times.
  - Logical parsing: `rtw89_dump_logical_efuse_map()` interprets 2-byte block headers and word-enable bits to expand physical data into the logical map.
  - Public AX entry points: `rtw89_parse_efuse_map_ax()`, `rtw89_parse_phycap_map_ax()`, `rtw89_read_efuse_ver()`, `rtw89_efuse_read_fw_secure_ax()`.
  - MSS/security decoding: `rtw89_efuse_recognize_mss_info_v1()` and `rtw89_efuse_recognize_mss_index_v0()` populate `rtwdev->fw.sec`.
- Dependencies/integration:
  - Depends on register definitions and chip metadata in `mac.h`/`reg.h`; chip ops callbacks `chip->ops->read_efuse()` and `read_phycap()` consume parsed buffers.
  - Stores success state in shared runtime structures: `rtwdev->efuse.valid`, `rtwdev->hal.cv`, and `rtwdev->fw.sec`.
  - Uses `rtw89_hex_dump()` under `RTW89_DBG_FW` to expose parsed logical maps when debug logging is enabled.
- Risks:
  - `rtw89_dump_physical_efuse_map_ddv()` returns early on polling failure without calling `rtw89_disable_efuse_pwr_cut_ddv()`, so failure paths can leave efuse power-cut state enabled.
  - `rtw89_parse_efuse_map_ax()` calls the DAV dump even when `dav_phy_size == 0`; because the wrapper treats zero size as success, this is harmless but easy to misread.
  - `rtw89_cnv_efuse_state_ax()` is a stub returning `0`; if AX later needs explicit state transitions, current callers will not enforce them.
  - MSS recognition encodes hardware-specific magic, including a special RTL8852B `(0xFF, 0x6E)` case; new efuse formats will need explicit updates here.
- Study notes:
  - Separate the two transport styles first: DDV is direct efuse controller access, DAV is XTAL-side access.
  - The logical map parser assumes the AX header format and skips the `sec_ctrl_efuse_size` prefix/suffix area; that boundary logic is important when comparing against BE code.
