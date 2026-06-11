# Research: sources/bpf-next/drivers/pci/controller/pcie-mediatek-gen3.c

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-mediatek-gen3.c`
- Purpose: MediaTek/Airoha Gen3 PCIe root-complex driver with controller-specific power sequencing, address translation tables, MSI/INTx interrupt domains, and suspend/resume support.
- Important symbols/configuration: `struct mtk_gen3_pcie_pdata` selects SoC-specific power-up logic, PHY reset names, SYS_CLK ready timing, and flags such as `SKIP_PCIE_RSTB`. `struct mtk_gen3_pcie` holds clocks, resets, PHY, IRQ domains, 8 MSI sets, and resource/translation state.
- Config/model: config accesses are synthesized by programming `PCIE_CFGNUM_REG` with bus/devfn/byte-enable info before generic config reads/writes. `mtk_pcie_startup_port()` sets RC mode, optional max generation and lane width restrictions, class code, MSI capture addresses, disables DVFS voltage requests, builds ATR translation windows from host resources, powers devices, and waits for link-up.
- IRQs/MSI: linear INTx domain plus a parent MSI domain spanning `8 * 32` vectors. `mtk_pcie_irq_handler()` demuxes controller status bits into INTx or per-set MSI handlers; per-vector ack/mask/unmask is done through each MSI set’s status/enable registers.
- Power flow: generic `mtk_pcie_power_up()` toggles PHY/MAC resets, powers PHY, enables runtime PM and clocks; `mtk_pcie_en7581_power_up()` has a distinct sequence with PBus syscon programming, different reset timing, and equalization preset programming because EN7581 cannot safely use the normal PE_RSTB flow.
- PM: suspend requests link-off/L2, powers endpoints down, saves IRQ masks, and powers the block off; resume reruns SoC power-up, restarts the port, and restores IRQ masks.
- Risks/study notes: the ATR builder can exhaust the maximum 8 tables on fragmented resource layouts. Link failure diagnostics rely on LTSSM state decoding, which is useful when bring-up stalls. Probe’s `pci_pwrctrl_create_devices()` error branch has an unreachable `dev_err_probe()` after `goto`, so failures there will not log through that call site.
