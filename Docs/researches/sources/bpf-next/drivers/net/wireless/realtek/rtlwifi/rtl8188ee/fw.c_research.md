# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/fw.c

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/fw.c`
- Purpose: firmware lifecycle and host-to-controller command path: firmware download, firmware readiness polling, H2C mailbox writes, power-mode/join/AP-offload commands, reserved-page packet download, and P2P PS offload programming.
- Important symbols/configuration: `_rtl88e_enable_fw_download()`, `_rtl88e_write_fw()`, `_rtl88e_fw_free_to_go()`, `_rtl88e_fill_h2c_command()`, `rtl88e_fill_h2c_cmd()`, `rtl88e_set_fw_pwrmode_cmd()`, `rtl88e_set_fw_rsvdpagepkt()`, `rtl88e_set_p2p_ps_offload_cmd()`, and the large static `reserved_page_packet`.
- Dependencies: low-level MAC register access (`REG_MCUFWDL`, HMEBOX regs, TSF, P2P regs), firmware metadata from `rtl_hal`, packet send path via `rtl_cmd_send_packet`, and H2C bitfield helpers/macros from `fw.h`.
- Integration role: bridges driver policy in `hw.c`/power management with the on-chip 8051 firmware. `rtl88ee_hw_init()` depends on `rtl88e_download_fw()`, and many `HW_VAR_*` cases in `hw.c` delegate to H2C senders here.
- Risks: visible error-handling weaknesses. `rtl88e_download_fw()` ignores `buse_wake_on_wlan_fw` and returns `0` even if `_rtl88e_fw_free_to_go()` failed; `_rtl88e_write_fw()` accepts `version` but does not use it; `rtl88e_set_fw_rsvdpagepkt()` ignores `b_dl_finished`. H2C write path busy-waits with spinlock choreography and fixed retry counts, so timing bugs are easy to hide.
- Study notes: the main model is “write firmware image into paged download RAM, poll ready bits, then use H2C mailboxes for runtime commands.” Reserved-page handling is important because firmware power-save features depend on preloaded management frames.
