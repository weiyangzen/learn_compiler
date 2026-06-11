# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-stm32.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-stm32.c`
- Purpose: STM32MP25 PCIe root-complex driver with suspend/resume support, syscfg-mediated LTSSM/mode control, GPIO PERST handling, and optional WAKE# wakeirq integration.
- Important symbols/configuration: `stm32_pcie_start_link()`/`stop_link()` only toggle `STM32MP25_PCIECR_LTSSM_EN` through syscfg. `stm32_add_pcie_port()` sets PHY mode, initializes PHY, programs RC mode in syscfg, deasserts PERST, and optionally installs a dedicated wake IRQ from child-node `wake` GPIO. Suspend/resume paths gate clock, optionally exit/re-init PHY, assert/deassert PERST, and delegate core state to `dw_pcie_suspend_noirq()`/`resume_noirq()`.
- Dependencies: DWC RC helpers, syscon lookup, `pcie-stm32.h`, PHY/clock/reset, child-node GPIOs for reset and wake, pinctrl PM states, runtime PM, and wake IRQ helpers.
- Integration role: Probe parses the first child root port for PHY/reset/wake, prepares the port, pulses controller reset, enables core clock and runtime PM, then calls `dw_pcie_host_init()`. Removal unwinds DWC host, clock, port resources, and runtime PM.
- Risks: Resume path depends on pinctrl switching before DBI access because REFCLK can be gated by CLKREQ# when no device is present. PERST GPIO is optional in parsing but `stm32_pcie_assert_perst()` assumes the descriptor exists, so caller discipline matters. Host ops struct is empty, so platform behavior is mostly encoded in generic start/stop link and PM hooks.
- Study notes: Compare this with `pcie-stm32-ep.c`; both share syscfg control but diverge in reset ownership and PM sequencing.
