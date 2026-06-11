# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/ahb.c

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/ahb.c`
- Purpose: AHB platform/bus frontend for ath10k on `qcom,ipq4019-wifi`, handling clocks, resets, MMIO resources, interrupt wiring, target wake/reset, and registration with ath10k core.
- Important symbols/config: `ath10k_ahb_{read32,write32}` and TCSR/GCC helpers wrap MMIO; `ath10k_ahb_clock_*` and `ath10k_ahb_rst_ctrl_*` manage platform resources; `ath10k_ahb_prepare_device` sequences clocks, scratch-register programming, reset release, host-ready flag, and target-init wait. `ath10k_ahb_hif_ops` and `ath10k_ahb_bus_ops` connect this backend to the generic ath10k core/PCI CE code.
- Dependencies/integration: strongly depends on reused PCI helpers (`ath10k_pci_*`) for CE pipes, IRQ flow, resource setup, NAPI, and HIF operations. Also depends on DT match data, platform resources, common ath10k core registration, and AHB constants from `ahb.h`.
- ABI/binary-facing details: writes target-visible scratch and core-control registers, translates target CPU addresses for QCA4019 CE access, and manipulates reset/clock hardware in a specific order. The probe path reads `SOC_CHIP_ID_ADDRESS` after bringing the target up.
- Risks: error handling spans multiple subsystems and must unwind clocks, resets, IRQs, CE resources, and core objects in the right order. AHB reuses PCI-private state (`ath10k_pci_priv(ar)->ahb[0]`), so struct layout coupling is high. The halt/reset sequence uses hardcoded register offsets and timing sleeps; platform variation risk is concentrated here.
- Study notes: read with `ahb.h` first, then trace probe -> resource init -> IRQ -> prepare device -> `ath10k_core_register`; afterwards compare with other bus frontends if needed.
