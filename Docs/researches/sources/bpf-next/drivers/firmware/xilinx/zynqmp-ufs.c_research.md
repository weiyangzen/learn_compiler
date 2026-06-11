# Research: sources/bpf-next/drivers/firmware/xilinx/zynqmp-ufs.c

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/xilinx/zynqmp-ufs.c`
- Purpose: small firmware-backed helper layer for UFS bring-up/status on Xilinx platforms.
- Important symbols: hard-coded secure register node IDs and offsets; `zynqmp_pm_is_mphy_tx_rx_config_ready()` checks `TXRX_CFGRDY`; `zynqmp_pm_is_sram_init_done()` checks SRAM init completion; `zynqmp_pm_set_sram_bypass()` modifies SRAM CSR bits; `zynqmp_pm_get_ufs_calibration_values()` reads an eFuse cache calibration value.
- Dependencies/integration: depends on secure register access helpers from the ZynqMP firmware layer (`zynqmp_pm_sec_read_reg`, `zynqmp_pm_sec_mask_write_reg`) and exports these helpers for UFS-related consumers elsewhere.
- Risks/study notes: register node IDs, offsets, and bit masks are fixed firmware/hardware ABI. There is no local platform probing in this file, so correctness depends on the surrounding ZynqMP firmware stack only exposing it on matching hardware.
