# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/fw.h

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/fw.h`
- Purpose: firmware ABI header defining C2H/H2C IDs, packed message structs, reserved-page types, firmware feature flags, firmware headers, scan/beacon constants, and bitfield packing/unpacking macros.
- Important symbols: `H2C_PKT_SIZE/H2C_PKT_HDR_SIZE`, `enum rtw_c2h_cmd_id`, `enum rtw_rsvd_packet_type`, `enum rtw_fw_feature`, `struct rtw_c2h_cmd`, `struct rtw_h2c_cmd`, `struct rtw_rsvd_page`, `struct rtw_fw_hdr`, `struct rtw_fw_hdr_legacy`.
- ABI/config role: every firmware message in `fw.c` is constructed by the `SET_*` macros here; every parsed C2H/report uses `GET_*` macros here. This is the driver-visible firmware protocol definition.
- Dependencies: requires endian/bitfield helpers (`le32p_replace_bits`, `u8p_replace_bits`, `le32_get_bits`, `GENMASK`, etc.) and shared driver structs (`rtw_dev`, `rtw_vif`, `rtw_fw_state`).
- Integration role: bridges low-level firmware transport and higher-level driver logic for scan offload, WoW, RA, adaptivity, reserved packets, and firmware download metadata.
- Risks: macros encode fixed byte/bit layouts directly into raw buffers; any firmware format mismatch will corrupt commands without type safety. Several enum values are magic protocol numbers, so compatibility depends on matching firmware generation.
- Study notes: for any `fw.c` routine, the quickest way to decode its payload is to map each `SET_*`/`GET_*` call back to this header.
