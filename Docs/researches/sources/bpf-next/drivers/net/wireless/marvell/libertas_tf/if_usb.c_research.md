# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/if_usb.c

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/if_usb.c`
- Purpose: USB transport for the thinfirm stack, including bootloader firmware download, normal bulk RX/TX, and integration with thinfirm ops.
- Key symbols: module param `fw_name`, `if_usb_ops`, `if_usb_probe()`, `if_usb_host_to_card()`, `if_usb_send_fw_pkt()`, `if_usb_receive()`, `if_usb_receive_fwload()`, `if_usb_prog_firmware()`, and `if_usb_reset_device()`.
- Dependencies/integration: uses thinfirm core APIs (`lbtf_add_card()`, `lbtf_remove_card()`, `lbtf_cmd_with_response()`, `lbtf_rx()`, `lbtf_cmd_response_rx()`, `lbtf_send_tx_feedback()`), plus wire constants from `if_usb.h`.
- Risks/study notes: probe collapses many error paths to `-ENOMEM`, obscuring true failure causes; `static int reset_count = 10` in firmware programming is shared across invocations; `if_usb_setup_firmware()` is called after `release_fw:` regardless of whether programming actually succeeded, so setup work can run after failure paths visible here.
