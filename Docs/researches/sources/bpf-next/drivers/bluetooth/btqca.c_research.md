# Research: sources/bpf-next/drivers/bluetooth/btqca.c

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btqca.c`
- Purpose: shared Qualcomm Atheros Bluetooth helper library, focused on UART firmware/NVM download and controller configuration.
- Important symbols/configuration: `qca_read_soc_version()`, `qca_uart_setup()`, `qca_download_firmware()`, `qca_tlv_check_data()`, `qca_tlv_send_segment()`, and BD-address helpers. It supports both TLV and ELF/MBN patch formats and many SoC-specific firmware naming rules.
- Firmware logic: patch/NVM files are requested, copied into mutable memory, optionally rewritten in-place (`EDL_TAG_ID_HCI`, `EDL_TAG_ID_DEEP_SLEEP`, `EDL_TAG_ID_BD_ADDR`), segmented into `MAX_SIZE_PER_TLV_SEGMENT` chunks, and sent with download-mode-dependent event expectations.
- Integration role: transport drivers call `qca_uart_setup()` after obtaining SoC version info. This function derives `rom_ver`, picks rampatch and NVM filenames, downloads both, disables SoC logging on selected chips, sets Microsoft vendor opcode where supported, issues HCI reset, optionally reads firmware build info, and validates BD-address state.
- Dependencies: HCI synchronous command helpers, firmware loader, vmalloc/vfree, and protocol definitions in `btqca.h`.
- Risks: filename selection is complex and chip-specific, with fallbacks for legacy naming; TLV parsing mutates downloaded NVM data and assumes format correctness; skipped-event download modes require synthetic command-complete injection to keep HCI flow control sane; board-ID-based filename construction is easy to misread because it changes prefixes and extension handling.
- Study notes: this file is best read in three layers: version query, firmware filename derivation, then generic segment sender. The transport-specific code mainly supplies transport to HCI and invokes these helpers.
