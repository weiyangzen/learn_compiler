# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6sll-pinfunc.h

Source group: `group-000688-bc2f899cab46`
Grouped report: `Docs/researches/groups/group-000688-bc2f899cab46_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6sll-pinfunc.h`

Purpose: machine-generated style pin multiplexing catalog for the i.MX6SLL DTS layer. It exports preprocessor symbols mapping each pad/function pair to the 5-cell tuple documented at the top: `<mux_reg conf_reg input_reg mux_mode input_val>`. Board `.dts/.dtsi` pinctrl groups consume these macros to describe IOMUXC routing without hard-coding register offsets inline.

Important symbols/configuration: every `MX6SLL_PAD_<PAD>__<FUNC>` macro is a concrete mux option. The naming exposes both the physical pad and logical peripheral function, including DCE/DTE UART variants, GPIO fallbacks, SD/eMMC signals, LCD, CSI, EPDC, ECSPI, I2C, audio, PWM, watchdog, and boot/config strap-style functions such as `SRC_BOOT_CFGxx`. The tuple fields encode mux register offset, pad config register offset, optional daisy-chain input select register, mux mode, and input select value. A large number of entries use `input_reg = 0x0000`, signaling no explicit daisy selection in this table.

Dependencies and integration role: this header depends on the Linux device-tree preprocessor flow and the i.MX pinctrl binding convention that interprets these 5-cell macros. It is effectively ABI-like for DTS sources: downstream board files reference these names directly, so renames would break build-time device-tree compilation.

Risks: the file is data-heavy and mechanically repetitive, so the main failure mode is silent pin misconfiguration from selecting the wrong near-duplicate macro. The UART DCE/DTE pairs are especially error-prone because TX/RX semantics swap by mode while sharing the same mux mode number in many entries. Pads often multiplex critical functions with GPIO, boot config, SD card detect/write-protect, or PMIC/watchdog lines, so incorrect selection can cause board bring-up failures that look unrelated. Because many entries differ only by `input_val`, daisy-chain mistakes are easy to miss in review.

Study notes: read this as a register lookup table, not executable logic. Start from a pad of interest, enumerate its alternate functions, then confirm whether the chosen function also requires an input select register/value. Comparing recurring peripheral families helps: e.g. `ECSPIx_*`, `UARTx_DCE_*` vs `UARTx_DTE_*`, and SD/LCD/EPDC overlap show how scarce pads are repurposed across designs.
