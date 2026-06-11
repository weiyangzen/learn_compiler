# Research: sources/bpf-next/drivers/usb/usbip/vudc_tx.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/usb/usbip/vudc_tx.c`
Transmit-side USB/IP completion path: builds `USBIP_RET_SUBMIT` and `USBIP_RET_UNLINK` PDUs, sends them with `kernel_sendmsg()`, and drains `udc->tx_queue` from `v_tx_loop()`. Important symbols are `setup_ret_submit_pdu()`, `v_send_ret_submit()`, `v_send_ret_unlink()`, and enqueue helpers `v_enqueue_ret_submit()` / `v_enqueue_ret_unlink()`. Integration is with the RX/transfer side through `tx_waitq` and completion queueing; main risks are send-size mismatch becoming hard TCP errors, isochronous scatter-gather assembly complexity, and allocation failure inside spinlock-context enqueue paths.
