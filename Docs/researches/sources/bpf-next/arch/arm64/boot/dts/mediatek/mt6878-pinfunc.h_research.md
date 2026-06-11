# Research: sources/bpf-next/arch/arm64/boot/dts/mediatek/mt6878-pinfunc.h

Source group: `group-000724-8aceed174550`
Grouped report: `Docs/researches/groups/group-000724-8aceed174550_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt6878-pinfunc.h`
- Purpose: SoC-specific pinmux definition table for MT6878. Every macro encodes one pad number plus one alternate-function selector as `(MTK_PIN_NO(pin) | func)`, giving DTS users stable symbolic values for pinctrl states.
- Important symbols/configuration: `PINMUX_GPIO<n>__FUNC_<name>` covers GPIO0-GPIO195. Function sets show the platform’s mux surface: touch-panel AO GPIOs, SCP/SPM/SSPM/MCUPM/APU/JTAG routes, multiple SPI/I2S/UART/I2C banks, MSDC/UFS/USB signals, BPI/ANT_SEL RF control lines, camera clocks/flash, debug monitor outputs, and display control pins.
- Dependencies: Includes local `"mt65xx.h"`, so the real encoding contract comes from `MTK_PIN_NO(...)` there. This header itself is pure preprocessor data; no structs or code.
- Integration role: Consumed by MediaTek DTS/DTSI pinctrl nodes so board descriptions can reference mux options symbolically instead of raw integers. The dense naming also exposes which peripherals compete for the same pads.
- Risks: The file is effectively a hardware ABI for board files; wrong macro choice silently assigns a valid but incorrect mux. Several pads expose many mutually exclusive debug/JTAG/UART/GPS/USB options, so conflicts are easy to create in DTS. Any renumbering or rename would break downstream device trees.
- Study notes: Pattern is uniform and likely generated. Low-number pads concentrate always-on/touch/debug signals; mid-range pads carry general peripheral muxing; high-number pads cover RF/BPI, storage, PMIC/SPMI, audio serial, connectivity, and SD/eMMC. Use per-pin groupings to understand resource contention.
