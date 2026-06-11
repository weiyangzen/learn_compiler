# Research: sources/bpf-next/drivers/bluetooth/btqca.h

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btqca.h`
- Purpose: protocol and API header for Qualcomm Atheros Bluetooth support.
- Important symbols/configuration: EDL opcodes/event IDs, TLV/NVM tag IDs, maximum TLV segment size, baud-rate enum, download-mode enum, SoC type enum, and helpers like `get_soc_ver`.
- Protocol structs: `qca_fw_config`, `edl_event_hdr`, `qca_btsoc_version`, `tlv_type_patch`, `tlv_type_nvm`, `tlv_type_hdr`, and `tlv_seg_resp`.
- Integration role: consumed by `btqca.c` and external Qualcomm transport drivers such as SMD/UART implementations; also provides `CONFIG_BT_QCA`-guarded API stubs.
- Risks: multiple protocol families are collapsed into one header, so callers must pair SoC type and file format correctly; `qca_fw_config.fwname` is only 64 bytes and all naming logic assumes that limit.
- Study notes: the enums encode most behavior switches seen in `btqca.c`; understanding `QCA_SKIP_EVT_*` and `enum qca_btsoc_type` is enough to follow most of the control flow.
