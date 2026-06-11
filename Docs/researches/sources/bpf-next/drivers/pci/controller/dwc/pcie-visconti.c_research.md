# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-visconti.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-visconti.c`
- Purpose: Toshiba Visconti DWC root-complex driver, with bring-up split across ULREG, SMU, and MPU register blocks.
- Important symbols/configuration: `struct visconti_pcie` contains DWC state and three MMIO regions. `visconti_pcie_host_init()` enables SMU clocks, releases resets, selects RC mode, sequences PERST, waits for PHY SRAM init/core reset release, and marks SRAM external load done. `visconti_pcie_cpu_addr_fixup()` strips `pp->io_base` from CPU addresses before outbound translation.
- Dependencies: DWC host core, platform IRQ named `intr`, three named memory resources (`ulreg`, `smu`, `mpu`), and reference/core/aux clocks. The host ops perform the actual hardware bring-up.
- Integration role: Probe only acquires resources and passes control to `dw_pcie_host_init()`. Start-link enables LTSSM, polls for L0, unmasks selected interrupts, and re-enables MPU access when link is up; stop-link reverses LTSSM and MPU state.
- Risks: Clocks are acquired but not explicitly enabled in visible code; hardware may rely on firmware or DWC core side effects, but it stands out. The address fixup is platform-specific and essential: wrong `io_base` would corrupt outbound mappings.
- Study notes: This is a concise example where most interesting logic is in host-init sequencing rather than runtime interrupt handling.
