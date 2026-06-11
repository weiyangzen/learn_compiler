# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_fw_if.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_fw_if.h`
- Purpose: shared firmware/driver interface constants for boot layout, mailbox layout, reset causes, and redundancy/binning state.
- Important symbols: `GAUDI2_EVENT_QUEUE_MSIX_IDX`, firmware offsets (`UBOOT_FW_OFFSET`, `LINUX_FW_OFFSET`), SRAM/mailbox base addresses, mailbox sizes/derived addresses, `GAUDI2_PLL_FREQ_LOW`, and `POWER_MODE_LEVELS`.
- Protocol enums: `enum gaudi2_fw_status` encodes staged bring-up (`PID`, `ARM`, `MGMT` up). `enum gaudi2_rst_src` is a bitmask-style reset-source set including cold/manual/PRSTN/soft/watchdog/FLR/ECC reset causes.
- Data structure: `struct gaudi2_redundancy_ctx` is `__packed` and endian-tagged (`__le32`, `__le64`), carrying redundancy counts and per-block masks for HBM, EDMA, TPC, VDEC, MME, NIC, RTR, HMMU/HIF, and XBAR isolation.
- Dependencies: this header assumes Linux endian/integer typedefs are already visible; it also depends on `GAUDI2_NUM_MME` for the `mme_pe_iso` array size.
- Risks/study notes: the interface is layout-sensitive because firmware and driver share it; the `LINUX_FW_OFFSET` comment says “8BM” but the value is `0x800000` (8 MiB); arithmetic-derived mailbox offsets should be treated as protocol ABI, not recomputed differently elsewhere.
