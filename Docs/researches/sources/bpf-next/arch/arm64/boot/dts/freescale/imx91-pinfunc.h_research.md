# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx91-pinfunc.h

Source group: `group-000722-989ec83ccc1a`
Grouped report: `Docs/researches/groups/group-000722-989ec83ccc1a_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx91-pinfunc.h`

Purpose: machine-readable pad mux table for i.MX91 DTS code. Each macro expands to the 5-cell tuple documented in the header, so board `.dts/.dtsi` pinctrl entries can select a pad function without hardcoding register offsets.

Important symbols/configuration:
- Every `MX91_PAD_*__*` macro encodes `<mux_reg conf_reg input_reg mux_mode input_val>`.
- Naming is `PAD__FUNCTION`, with one pad producing multiple alternate functions such as GPIO, UART, I2C, SPI, SAI, USDHC, ENET, JTAG, FLEXIO, CAN, PDM, TPM.
- `input_reg == 0x0000` usually means no daisy-chain input select is needed; nonzero `input_reg` plus `input_val` identify routed input paths.
- The file is pure data: no helper macros besides the include guard and tuple comment.

Dependencies/integration role:
- Intended for inclusion by Freescale/NXP arm64 DTS sources under the Linux pinctrl binding model.
- Numeric fields must match the SoC pinctrl driver/register layout; DTS consumers rely on exact values rather than symbolic decoding logic here.

Risks:
- ABI-like fragility: changing tuple order, register offsets, or numeric IDs would silently break board pinctrl configurations.
- Large generated tables are typo-prone; duplicated functions on different pads with different `input_val` settings are easy to misread.
- Some functions appear on debug/JTAG pads and storage/network pads, so board authors can accidentally disable critical debug or boot paths.

Study notes:
- This is structurally a binding header, not executable logic.
- Read it by subsystem clusters: early pads cover DAP/JTAG and GPIO; later blocks cover ENET, SD/USDHC, I2C/UART/PDM/SAI.
- Compare with `imx93-pinfunc.h`: i.MX91 keeps the same overall schema but uses different register addresses and some different function inventory.
