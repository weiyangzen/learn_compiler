# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/fw_common.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/fw_common.c`
Purpose: shared firmware transport/control helpers: enable download mode, write paged firmware, wait for checksum/ready state, reset 8051, poll FW init, and send H2C commands.

Important symbols/configuration: `rtl92d_enable_fw_download()`, `rtl92d_write_fw()`, `rtl92d_fw_free_to_go()`, `rtl92d_firmware_selfreset()`, `rtl92d_fw_init()`, and `rtl92d_fill_h2c_cmd()`. H2C uses four hardware mailboxes plus optional extension bytes; synchronization is via `rtlhal->h2c_setinprogress` and `rtlpriv->locks.h2c_lock`.

Dependencies/integration: depends on register definitions in `reg.h`, firmware layout macros in `fw_common.h`, transport helpers like `rtl_fw_page_write`, and power-state checks from `rtl_ps_ctl`. `rtl8192de/fw.c` builds its download flow on top of these primitives.

Risks/study notes: H2C path busy-waits with `udelay()` and hand-rolled retry counters, so misuse in atomic/latency-sensitive paths matters. The command encoder only handles payload lengths `1...5`; larger lengths silently fall into an error path.
