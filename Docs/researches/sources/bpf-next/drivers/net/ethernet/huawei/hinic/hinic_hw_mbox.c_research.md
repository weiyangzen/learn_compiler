# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mbox.c

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mbox.c`
- **Purpose:** Implements function-to-function mailbox transport, primarily PF<->VF messaging, with segmentation, AEQ delivery, write-back completion, callback dispatch, and VF command validation.
- **Key flow:** `hinic_func_to_func_init()` allocates per-function receive state, write-back DMA status, workqueue, and AEQ callbacks. Sending goes through `hinic_mbox_to_func()` -> `send_mbox_to_func()` -> per-segment `send_mbox_seg()`. Receiving is reconstructed in `recv_mbox_handler()`, then dispatched asynchronously.
- **Important symbols/config:** Mailbox header bitfields, 48-byte segment size, 2040-byte payload limit, completion timeouts, message-id rollover, per-function mailbox arrays sized by `HINIC_MAX_FUNCTIONS`, and callback state bits.
- **Security/validation role:** PF-side `comm_pf_mbox_handler()` only forwards a whitelist of COMM commands from VFs; helpers like `check_cmdq_ctxt()`, `check_hwctxt()`, and `check_set_wq_page_size()` enforce structural constraints before relaying to mgmt.
- **Dependencies:** Uses AEQ callbacks, HWIF register access, mgmt messaging for PF forwarding and VF random-ID setup, and command-queue/IO context headers for validation.
- **Integration role:** This is the control path used when a VF cannot speak directly to management firmware; PF acts as validator/forwarder.
- **Risks:** Large persistent per-function buffers (`mbox_send` and `mbox_resp` arrays for 512 functions) are memory-heavy. Sequence handling is manual and drops invalid streams quietly after logging. The random-ID anti-spoof mechanism is only active when firmware supports it.
- **Study notes:** Read receive path in order: `hinic_mbox_func_aeqe_handler()` -> `recv_mbox_handler()` -> `recv_func_mbox_handler()`. Then inspect PF whitelist validation near `hw_cmd_support_vf`.
