# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/if_usb.c

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_usb.c`
- Purpose: USB transport driver for classic Libertas, handling endpoint setup, firmware boot/download, bulk RX/TX URBs, event/command/data demux, device reset, and PM.
- Key symbols: firmware `fw_table`, `if_usb_card` helpers, `if_usb_receive()`, `if_usb_receive_fwload()`, `if_usb_send_fw_pkt()`, `usb_tx_block()`, `if_usb_host_to_card()`, `check_fwfile_format()`, `if_usb_prog_firmware()`, and `if_usb_setup_firmware()`.
- Dependencies/integration: uses Linux USB APIs plus `host.h`, `cmd.h`, and core hooks such as `lbs_add_card()`, `lbs_start_card()`, `lbs_process_rxed_packet()`, `lbs_notify_command_response()`, `lbs_queue_event()`, `lbs_send_tx_feedback()`, `lbs_suspend()`, and `lbs_resume()`.
- Risks/study notes: firmware loading is stateful and retry-heavy, with timer-based completion and CRC retry logic; `static int reset_count = 10` in `if_usb_prog_firmware()` is process-wide state, not per-device; TX path allows only one anchored TX URB at a time; event packets overload upper bits for TX feedback.
