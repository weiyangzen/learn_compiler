# Research: sources/bpf-next/drivers/mailbox/zynqmp-ipi-mailbox.c

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mailbox/zynqmp-ipi-mailbox.c`
- Xilinx/ZynqMP IPI mailbox driver. One platform device owns multiple child mailbox devices, each with fixed TX/RX channels backed by firmware-managed IPI mailboxes accessed through SMC/HVC calls.
- Key symbols: `zynqmp_ipi_fw_call()` abstracts SMC vs HVC; `zynqmp_ipi_mbox_probe()` registers a child `struct device` and mailbox controller; `zynqmp_ipi_setup()` maps explicit request/response buffers, while `versal_ipi_setup()` derives buffer windows from encoded message-buffer addresses to support mixed buffered/bufferless IPIs.
- Risks/study notes: IRQ handling scans all mailboxes on every interrupt and re-queries firmware state, so fanout cost scales with child count; SGI mode is more complex, using per-CPU IRQs plus CPU hotplug callbacks; buffer setup is DT/firmware-contract heavy, especially the Versal address-bit derivation using `SRC_BITMASK`, `DEST_OFFSET`, and `RESP_OFFSET`.
