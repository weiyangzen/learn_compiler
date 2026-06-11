# Research: sources/bpf-next/drivers/clk/stm32/clk-stm32mp25.c

Source group: `group-001185-63425b557d1d`
Grouped report: `Docs/researches/groups/group-001185-63425b557d1d_research.md`

## `sources/bpf-next/drivers/clk/stm32/clk-stm32mp25.c`
- Purpose: STM32MP25 RCC driver, structurally similar to MP21 but with a broader peripheral set (DSI/LVDS/GPU/USB3/ETH switch/etc.) and firewall access acquired once at probe time.
- Important symbols/configuration:
  - Parent index enum is larger than MP21 and includes display/video-specific sources plus `PLL3` and `DSI_TXBYTE`.
  - `stm32mp25_muxes[]` cover ADC, DSI/LVDS, DTS, MCO, USB PHY, and USB3/PCIe PHY selection.
  - `stm32mp25_gates[]` is extensive and uses mostly local RCC gate bits rather than APB set/clear banks.
  - Clock objects follow the same pattern: many bus/kernel gates plus composites for muxed endpoints (`ck_ker_adc*`, `ck_ker_usb*`, DSI/LVDS, MCO, DTS).
  - DSI lane-byte clock is notable: `dsiblane_src[]` uses one parent by fixed index and one parent by direct `clk_hw` pointer to `ck_ker_ltdc.hw`.
  - `stm32mp25_check_security()` reuses the MP21 RCC access logic, but firewall access uses a global `firewall` populated once in probe; `-ENODEV` from firewall lookup is treated as “assume access”.
  - `stm32mp25_reset_cfg[]` maps a very large reset space, including paired DLL resets and various multimedia/USB/PCIe blocks.
- Dependencies: same core/reset/firewall stack as MP21, plus MP25-specific RCC and DT binding headers.
- Integration role: another data-only frontend for `stm32_rcc_init()`, with probe additionally performing `stm32_firewall_get_firewall()`.
- Risks:
  - There appears to be a likely typo: `CK_MCO2` is registered with security ID `MP25_RIF_RCC_MCO1` instead of `MP25_RIF_RCC_MCO2`.
  - Global `firewall` state is process-wide for this driver file; fine for one device instance, but notable.
  - Some clocks share gate IDs while representing different functional outputs, so core gate refcount correctness is critical.
  - Mixed parent specification styles (`.index`, `.hw`) increase review surface for dependency cycles and registration order.
- Study notes: MP25 is the richest example of the generic framework handling modern SoC complexity. It is also the best place to inspect for table mistakes because most of the logic is declarative.
