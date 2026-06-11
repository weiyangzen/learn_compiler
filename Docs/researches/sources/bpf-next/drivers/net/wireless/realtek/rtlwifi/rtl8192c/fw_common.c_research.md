# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/fw_common.c

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/fw_common.c`
- Purpose: shared firmware transport layer: enable/disable download mode, page/block firmware writes, ready polling, H2C mailbox commands, firmware self-reset, reserved-page packet programming, and P2P power-save offload setup.
- Important symbols: `rtl92c_download_fw`, `rtl92c_fill_h2c_cmd`, `rtl92c_firmware_selfreset`, `rtl92c_set_fw_pwrmode_cmd`, `rtl92c_set_fw_rsvdpagepkt`, `rtl92c_set_fw_joinbss_report_cmd`, `rtl92c_set_p2p_ps_offload_cmd`.
- Dependencies/integration: uses common PCI/core/efuse helpers plus 8192CE `reg.h`/`def.h`. This is the shared control-plane bridge between host driver state and onboard MCU firmware.
- Risks/study notes: `_rtl92c_fill_h2c_command()` serializes mailbox access with a spinlock plus busy-wait loops; failures mostly log and break rather than propagating rich errors. `rtl92c_download_fw()` logs when `_rtl92c_fw_free_to_go()` fails but still returns `0`, which can hide firmware-start failures from callers. Reserved-page contents are hard-coded byte templates patched in place.
