# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-stm32-ep.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-stm32-ep.c`
- Purpose: STM32MP25 PCIe endpoint driver. It is host-reset-driven: PERST GPIO changes trigger endpoint teardown/reinit, resource control, and LTSSM enable/disable.
- Important symbols/configuration: `struct stm32_pcie` holds DWC state plus syscfg regmap, reset, PHY, clock, PERST GPIO/IRQ. `stm32_pcie_perst_assert()` disables LTSSM, notifies EPC deinit, drops resources, and runtime-PM puts the device. `stm32_pcie_perst_deassert()` runtime-resumes, re-enables PHY/clock, reinitializes DWC EP registers, notifies EPC, and re-enables LTSSM.
- Dependencies: DWC EP helpers, syscon lookup by compatible `st,stm32mp25-syscfg`, `pcie-stm32.h` register definitions, runtime PM, PHY/clock/reset frameworks, and a reset GPIO used as PERST input/IRQ source.
- Integration role: Probe sets EP mode in syscfg, toggles reset control, initializes `dw_pcie_ep`, enables resources, requests the PERST threaded IRQ with `IRQ_NOAUTOEN`, and leaves link start/stop to simply enable/disable that IRQ. Endpoint register contents must be rewritten after every `phy_init()` because PHY reset clears DBI state.
- Risks: Resource lifetime is tightly coupled to host PERST behavior; missing or noisy PERST would break endpoint availability. `stm32_add_pcie_ep()` enables resources immediately, while PERST deassert path also enables them later, so understanding the initial power state matters. Only INTx and MSI are supported in `raise_irq`.
- Study notes: This is a clear example of an endpoint whose DBI programming is not persistent across PHY init, forcing explicit reprogramming on each PERST cycle.
