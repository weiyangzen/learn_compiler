# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/pci_be.c

Source group: `group-002896-f9f79e5ee542`
Grouped report: `Docs/researches/groups/group-002896-f9f79e5ee542_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/pci_be.c`
- Purpose: BE-generation PCIe specialization layer implementing `struct rtw89_pci_gen_def`, BE-specific LTR handling, interrupt definitions, power/L1/SER workarounds, DMA idle/reset logic, and BE-oriented mode programming.
- Important symbols/configuration: BE-specific ASPM/L1SS/CLKREQ handlers; `rtw89_pci_set_io_rcy_be()` for watchdog-based I/O recovery timers; `rtw89_pci_ctrl_trxdma_pcie_be()` and `rtw89_pci_ctrl_wpdma_pcie_be()` for HAXI/DMA gating; `rtw89_pci_mode_op_be()` for RXBD/burst/tag timing programming; `rtw89_pci_rst_bdram_be()` and `rtw89_pci_clr_idx_all_be()` for ring reset; exported `rtw89_pci_ltr_set_v2`, `rtw89_pci_isr_be`, `rtw89_pci_isr_be_v1`, `rtw89_pci_gen_be`, `rtw89_pm_ops_be`.
- Dependencies/integration: reuses the generic flow in `pci.c` through `rtw89_pci_ops_reset()` and callback wiring in `rtw89_pci_gen_be`; relies on BE register definitions from `pci.h`, generic MAC helpers (`rtw89_mac_ctrl_hci_dma_trx`), chip identity from `rtwdev->chip`, and HAL revision/CID fields for narrow workarounds.
- Integration role: this file is the policy/mechanics backend selected by `rtw89_pci_info->gen_def` for BE chips. Generic code in `pci.c` stays mostly unchanged because BE-specific differences are isolated here: different DMA enable model, interrupt topology, SER setup, low-power programming, and LTR register block.
- Risks: behavior is highly chip/CV/CID gated, especially for `RTL8922A` and `RTL8922D`; some helpers mix BE and AX register names (`R_AX_PCIE_MIX_CFG_V1`, `R_AX_L1_CLK_CTRL`) intentionally or accidentally, which is worth auditing during porting; BE queue topology differs from AX, so address tables and clear-mask selection must match the exact silicon generation.
- Study notes: trace `rtw89_pci_gen_be` first, then map each callback back into the generic call sites in `pci.c`. The most valuable areas are pre-init/post-init sequencing, LTR programming in `rtw89_pci_ltr_set_v2()`, and PL1/SER suspend-resume handling, since those are where BE most clearly diverges from AX behavior.
