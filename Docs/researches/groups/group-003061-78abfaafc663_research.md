## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f429.c`
Purpose: SoC-specific pinctrl description for STM32F429. The file is almost entirely a static pin/function table plus the minimal platform-driver glue needed to hand that table to the common STM32 pinctrl core.

Important symbols/configuration: `stm32f429_pins[]` is the authoritative mux database, built with `STM32_PIN`, `PINCTRL_PIN`, and `STM32_FUNCTION` macros from `pinctrl-stm32.h`. Alternate-function numbers are encoded directly in the table (`0` GPIO, `16` EVENTOUT, `17` ANALOG, others peripheral-specific). `stm32f429_match_data` packages `.pins` and `.npins = ARRAY_SIZE(...)`. `stm32f429_pctrl_match[]` binds DT compatible `st,stm32f429-pinctrl` to that match data. `stm32f429_pinctrl_driver` delegates probing to shared `stm32_pctl_probe`, and `arch_initcall(stm32f429_pinctrl_init)` registers the driver during early boot.

Dependencies/integration role: Depends on Linux platform-driver and OF match infrastructure plus the shared STM32 pinctrl core in `pinctrl-stm32.h`. This file’s only runtime role is to supply per-package/per-SoC mux metadata to the generic STM32 pinctrl driver.

Risks: There is essentially no logic here, so correctness lives in the data. Any wrong AF number, missing alternate function, mislabeled signal, or wrong DT compatible silently misroutes hardware. Because the table is large and repetitive, review risk is high for copy/paste mistakes and cross-SoC drift.

Study notes: F429 exposes dense mappings across GPIO, timers, USART/UART, SPI/I2S, ETH, FMC, DCMI, OTG, LCD, CAN, SDIO, and trace/debug pins. The common pattern is “large descriptor array + match data + OF match + shared probe,” which repeats across the STM32 family files.

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f469.c`
Purpose: Same structure as F429, but for STM32F469, with a different mux table reflecting this SoC’s expanded peripheral set.

Important symbols/configuration: `stm32f469_pins[]` is the core asset. It keeps the same macro-based schema and common AF conventions, but adds F469-specific functions visible in the table such as `QUADSPI_*`, `DSIHOST_TE`/`DSI_TE`, and more LCD overlays on pins that differ from F429. Registration flow is unchanged: `stm32f469_match_data`, OF compatible `st,stm32f469-pinctrl`, `stm32f469_pinctrl_driver`, and `arch_initcall`.

Dependencies/integration role: Same shared dependencies as the other STM32 pinctrl descriptions. This file integrates only through `stm32_pctl_probe`, which must understand the descriptor format defined in `pinctrl-stm32.h`.

Risks: Data accuracy is again the main risk. One visible wrinkle is that the descriptor list is sparse near the end: pin numbers jump from `PJ5` (`149`) to `PJ12` (`156`), and later to `PK3` (`163`), so the array is not numerically contiguous even though `.npins` uses descriptor count. Any code that assumes contiguous local numbering would be wrong; the shared core must rely on stored pin numbers inside each descriptor, not array index. As with the other files, SoC-to-SoC copy divergence is easy to miss in review.

Study notes: Compared with F429, this table clearly adds richer display/QSPI support and some remapped LCD/DSI-related functions. The file is a good example of how STM32 pinctrl support is factored: no policy here, only a declarative SoC database.

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f746.c`
Purpose: SoC-specific pinctrl database for STM32F746, again using the common STM32 pinctrl core.

Important symbols/configuration: `stm32f746_pins[]` encodes the alternate-function matrix. Compared with the F4 files, visible additions include `SAI2_*`, `SPDIFRX_*`, `LPTIM1_*`, `HDMI_CEC`, `SDMMC1_*`, and more explicit `I2S1_*`/`I2S2_*` signal naming. Glue objects are standard: `stm32f746_match_data`, OF compatible `st,stm32f746-pinctrl`, platform driver using `stm32_pctl_probe`, and `arch_initcall`.

Dependencies/integration role: Same Linux headers and same dependency on `pinctrl-stm32.h` for struct/macro definitions and the shared probe routine. The file contributes no standalone behavior beyond registering the F746 description with the driver core.

Risks: Table-driven code means functional bugs will present as incorrect hardware muxing rather than obvious software failures. Newer peripherals like SAI, SPDIFRX, LPTIM, and SDMMC widen the validation surface. Naming consistency matters because bindings and debug output likely expose these function strings directly.

Study notes: F746 is a transition point toward richer multimedia and low-power peripheral coverage. The important reading strategy is to compare it against F429/F469 and note which AF slots are reused for newer blocks rather than treating each line as independent.

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32f769.c`
Purpose: SoC-specific STM32F769 pinctrl description, following the same declarative structure but with a broader peripheral map than F746.

Important symbols/configuration: `stm32f769_pins[]` is the primary content. Visible additions/changes versus F746 include `MDIOS_*`, `CAN3_*`, `DFSDM_*`, `SDMMC2_*`, `DSI_TE`, and extra remaps for UART/I2C/SPI/LCD. The support objects remain boilerplate: `stm32f769_match_data`, `stm32f769_pctrl_match[]` for `st,stm32f769-pinctrl`, a platform driver whose `.probe` is `stm32_pctl_probe`, and `arch_initcall`.

Dependencies/integration role: Same OF/platform-driver path and same dependency on the common STM32 pinctrl header/core. The common core is responsible for turning this descriptor table into actual pinctrl/pinmux operations.

Risks: This is one of the richest tables in the set, so surface area for wrong AF assignments is larger. The file mixes many overlapping subsystems on the same pins: Ethernet, display, QSPI, DFSDM, SDMMC, CAN, audio, and debug/trace. That increases the chance of subtle board bring-up problems if even one function label or AF number is off. Review should watch especially for near-duplicate lines copied from F746 and then partially edited.

Study notes: F769 extends the F7-family data model rather than changing the architecture. The new value in studying it is understanding how higher-end SoCs pack additional interfaces into the same shared descriptor format without adding file-local logic.

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32h743.c`
Purpose: SoC-specific pinctrl database for STM32H743. This is the same driver pattern as the F4/F7 files, but the function table reflects the more complex H7 peripheral set.

Important symbols/configuration: `stm32h743_pins[]` is the key artifact. It introduces many H7-era functions visible in the table: `HRTIM_*`, `LPUART1_*`, `CAN*_RXFD/TXFD`, `SAI4_*`, `SWPMI_*`, more `DFSDM_*`, comparator-linked break inputs like `TIM*_BKIN_COMP12`, richer FMC signal aliases (`FMC_DA*`), and additional timer/LPTIM routing. Standard registration remains unchanged: `stm32h743_match_data`, DT compatible `st,stm32h743-pinctrl`, `stm32h743_pinctrl_driver`, and `arch_initcall`.

Dependencies/integration role: Depends on the shared STM32 pinctrl framework and Linux OF/platform-driver infrastructure. This file is the H743-specific mux catalogue consumed by the generic `stm32_pctl_probe` path.

Risks: Highest complexity in this group. The H7 table has dense AF reuse, more timer break/comparator variants, FD-CAN naming, and more multifunction audio/control signals. That makes mislabeling or AF-number drift more likely and harder to detect. Since the file contains only static data, there are no guards against inconsistent or duplicated entries.

Study notes: H743 shows the scalability of the descriptor approach: the same `stm32_desc_pin` model covers much richer silicon without changing file structure. When studying, group pins by subsystem families rather than by port line; otherwise the table is too repetitive to reason about efficiently.
