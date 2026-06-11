# Research: sources/bpf-next/drivers/rpmsg/qcom_glink_smem.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/qcom_glink_smem.c`
- Purpose: GLINK transport backend using Qualcomm SMEM rather than a fixed RPM message-RAM TOC.
- Important symbols: `qcom_glink_smem` is a standalone device-like edge object; `glink_smem_pipe` holds little-endian head/tail pointers, FIFO pointer, and backpointer to the SMEM edge. SMEM item IDs `478/479/480` are hard-coded transport descriptor/TX/RX allocations.
- Core logic: RX FIFO handle is fetched lazily in `glink_smem_rx_avail()`. TX capacity subtracts `FIFO_FULL_RESERVE` and `TX_BLOCKED_CMD_RESERVE`. `glink_smem_tx_write()` writes header+payload, aligns head to 8 bytes, then uses `wmb()` before publishing the new head.
- Dependencies/integration: relies on `qcom_smem_alloc/get()`, OF `qcom,remote-pid`, IRQ + mailbox, and `qcom_glink_native_probe()` with `GLINK_FEATURE_INTENT_REUSE`. `qcom_glink_smem_register()`/`unregister()` are exported for other Qualcomm code to create/destroy an edge.
- Risks: RX FIFO acquisition failure only logs and returns 0 available bytes, which can degrade into silent receive starvation. Descriptor size is fixed at 32 bytes; any firmware format drift is rejected. Cleanup relies on `device_unregister()` after `device_register()`, so partial-registration paths matter.
- Study notes: unlike the RPM backend, this one allocates SMEM items when missing and exposes a library-style registration API instead of a platform driver.
