# Research: sources/bpf-next/drivers/bus/mhi/host/boot.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/boot.c`
- Purpose: host-side boot and crashdump path for MHI devices. It manages BHI/BHIE firmware download, RDDM setup/download, fallback boot handling, and firmware-state transitions.
- Important symbols: `mhi_rddm_prepare()`, `mhi_download_rddm_image()`, `mhi_fw_load_bhi()/bhie()`, `mhi_alloc_bhi_buffer()/bhie_table()`, `mhi_fw_load_handler()`, `mhi_download_amss_image()`.
- Dependencies/integration: uses DMA-coherent buffers, firmware API, BHI/BHIE register programming, MHI PM state machine helpers, and controller policy fields like `seg_len`, `fbc_download`, `fw_image`, `edl_image`, `sbl_size`.
- Risks/study notes: boot flow is highly mode-dependent: plain BHI, segmented BHIE, or FBC staged load. Panic-time RDDM collection bypasses normal locking rules by design. Vector-table construction is binary-format sensitive and central to both firmware and ramdump transfers.
