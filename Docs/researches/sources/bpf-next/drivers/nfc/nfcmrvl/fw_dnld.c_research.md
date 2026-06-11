# Research: sources/bpf-next/drivers/nfc/nfcmrvl/fw_dnld.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/fw_dnld.c`
- Purpose: transport-agnostic firmware download state machine for Marvell NCI controllers. It drives reset/init/config/logical-connection setup, pushes helper/firmware chunks, then boots back into normal NCI mode.
- Important symbols: `FW_DNLD_TIMEOUT`, `STATE_*`, `SUBSTATE_*`, fixed response patterns like `nci_pattern_core_reset_ntf`, and helpers such as `alloc_lc_skb()`, `fw_dnld_over()`, `process_state_*()`.
- Dependencies: Linux firmware API, NCI core (`nci_send_cmd`, `nci_send_frame`, `nci_skb_alloc`), `nfcmrvl_private`, transport callback `if_ops->nci_update_config()`, and reset/halt helpers from the common driver.
- Integration role: receives raw frames via `nfcmrvl_fw_dnld_recv_frame()`, queues them to a dedicated workqueue, and reports completion through `nfc_fw_download_done()`. It is entered from `nfcmrvl_fw_dnld_start()` and temporarily owns RX handling while `fw_download_in_progress` is set.
- Risks: firmware header validation is shallow (`magic` and `phy` only); chunk offsets/lengths are later trusted. `process_state_init()` and `process_state_open_lc()` use `>= skb->len` length tests, which look like off-by-one rejects on exact-length packets. `process_state_fw_dnld()` accesses `skb->data[0]` before proving post-pull length is nonzero, and it never bounds-checks requested chunk sizes against the firmware image.
- Study notes: the BootROM speaks a small helper protocol over a proprietary logical connection (`NCI_CORE_LC_CONNID_PROP_FW_DL`), not plain firmware blobs. The driver can stage an optional helper first, then wait for another reset notification and repeat for the real firmware.
