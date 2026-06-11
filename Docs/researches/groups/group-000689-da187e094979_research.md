## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6ul-pinfunc.h`
Purpose: master pad-mux constant table for i.MX6UL. Every `#define` encodes one alternate function for one pad as a 5-field tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.

Important symbols/configuration: naming is `MX6UL_PAD_<pad>__<function>`. Repeated pad names expose all legal mux targets, including GPIO, UART, I2C, ENET, USDHC, LCDIF, CSI, ECSPI, SAI, NAND, watchdog, clock, and boot/reset paths. `input_reg`/`input_val` distinguish daisy-chain routing for input-capable functions; many output-only functions use `0x0000` there.

Dependencies: this header is self-contained and guarded by `__DTS_IMX6UL_PINFUNC_H`. Its data model assumes downstream DTS consumers understand 5-cell pin tuples.

Integration role: this is the base compatibility layer for board DTS pinctrl data on i.MX6UL-family parts. It is also the direct dependency of `imx6ull-pinfunc.h`, which imports and selectively overrides parts of this table.

Risks: the file is purely declarative, so correctness depends entirely on literal register offsets and selector values. Manual edits are easy to get wrong, especially where one signal has multiple DCE/DTE encodings or nonzero `input_val` selections. Because macros are flat text, duplicate names or silent copy/paste errors would only surface through DTS/runtime behavior.

Study notes: read by pad, not by function. For a given pad, compare all suffixes to see available multiplexing choices; for a given peripheral, search by suffix. Watch for dual UART DCE/DTE mappings and for pads that expose reset/boot/watchdog semantics, since those are higher-risk than ordinary GPIO reuse.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6ull-pinfunc-snvs.h`
Purpose: small SNVS-domain pin table for i.MX6ULL low-power/secure pads. It covers only boot mode pads and `SNVS_TAMPER0..9`.

Important symbols/configuration: macros use the same 5-field tuple layout as i.MX6UL, but every visible entry maps only to `GPIO5_IOxx`. Offsets are local to this SNVS block and use uppercase hex formatting consistently.

Dependencies: self-contained header with `__DTS_IMX6ULL_PINFUNC_SNVS_H` guard. It complements, rather than includes, the main i.MX6ULL pinfunc header.

Integration role: supplies pin constants for the always-on/SNVS pad bank, which is typically handled separately from the main IOMUXC pad space.

Risks: minimal surface area, but these pads are often security, wakeup, or boot-related, so a wrong tuple can have outsized impact. There are no alternate-function variants visible here, so any missing SNVS mux choices would have to live elsewhere.

Study notes: treat this as a separate namespace from the main pad header. The offset pattern is compact and sequential, which makes it a good reference for understanding SNVS-only pad encoding.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6ull-pinfunc.h`
Purpose: i.MX6ULL extension layer over the i.MX6UL base table. It imports `imx6ul-pinfunc.h`, then patches shared definitions and adds 6ULL-only mux options.

Important symbols/configuration: the first block explicitly `#undef`s and redefines several inherited UART5-related macros, changing their `input_val` selections. The second block adds new `MX6ULL_PAD_...` macros for i.MX6ULL-only functions, notably EPDC mappings on ENET/LCD pads and ESAI mappings on CSI pads, mostly using mux mode `0x9`.

Dependencies: hard dependency on `#include "imx6ul-pinfunc.h"`. Consumers therefore get the full i.MX6UL table plus these deltas in one namespace.

Integration role: this is the compatibility shim for 6ULL boards: reuse the 6UL definitions where identical, override where the silicon routing differs, and expose new peripherals only present on 6ULL.

Risks: macro override ordering matters. Any consumer that includes the base header directly instead of this one will miss the corrected UART5 daisy values and all 6ULL-only signals. The mixed `MX6UL_...` and `MX6ULL_...` naming is intentional here but easy to misuse during review.

Study notes: the key thing to learn is the delta model. First inspect the `#undef` section for behavioral differences versus 6UL, then scan the `MX6ULL_` additions to see what hardware blocks 6ULL adds over the base part.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx7d-pinfunc.h`
Purpose: large i.MX7D pad/function database, again encoded as 5-cell tuples `<mux_reg conf_reg input_reg mux_mode input_val>`.

Important symbols/configuration: macros are split across multiple pad domains, including `LPSR_GPIO1_IOxx` low-power pads and the main SoC pads. Naming stays `MX7D_PAD_<pad>__<function>`. Visible alternatives span GPIO, PWM/FLEXTIMER, watchdog, UART, I2C, ECSPI, ENET, EPDC, LCD, SD, NAND, SAI, FlexCAN, SIM, USB, GPT, and boot/clock signals. Many entries show explicit daisy-chain registers, which is important on parts with many crossbar-style input routes.

Dependencies: self-contained header guarded by `__DTS_IMX7D_PINFUNC_H`. Like the other pinfunc headers, it assumes DTS-side consumers know how to interpret the tuples.

Integration role: central mux description for i.MX7D board/device-tree pin configuration, including both low-power pad bank and the main IOMUXC-controlled pads.

Risks: this file is dense enough that review mistakes are likely. There are many near-duplicate function names differing only by DCE/DTE direction or by ENET1/ENET2 block, and several pads carry high-impact boot/debug/display functions. Because the table is monolithic, SoC-revision deltas are not separated the way they are for 6UL/6ULL.

Study notes: start with the LPSR block to understand the low-power bank, then move to major functional clusters: EPDC/LCD, UART/I2C/SPI, storage, and ENET. Search by suffix when tracing a peripheral, but confirm the input selector because the same signal can appear on multiple pads with different `input_val`s.

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx7ulp-pinfunc.h`
Purpose: i.MX7ULP pad mux table. Unlike the other headers, its tuple shape is 4 cells: `<mux_conf_reg input_reg mux_mode input_val>`.

Important symbols/configuration: macros are named `IMX7ULP_PAD_<pad>__<function>` and are organized by port groups (`PTC`, `PTD`, `PTE`, `PTF`). Visible functions cover GPIO-like port pins, TRACE, LPUART, LPI2C, LPSPI, TPM, FXIO, framebuffer/external bus (`FB_*`), SDHC, USB ULPI/OC/PWR/ID, and VIU display/video signals. Some functions have `input_reg` `0x0000`, reflecting output-only or no daisy selection.

Dependencies: self-contained under `__DTS_IMX7ULP_PINFUNC_H`. Consumers must use the 4-cell format documented here; it is not wire-compatible with the 5-cell i.MX6/i.MX7D headers.

Integration role: provides the SoC-specific pad selector constants for i.MX7ULP DTS data, with a different encoding model matching that hardware’s mux controller.

Risks: the changed tuple arity is the main trap. Reusing tooling or DTS fragments written for the 5-cell headers would be wrong. The header also mixes conventional peripheral muxing with FB/VIU/USB ULPI roles on the same pads, so subsystem conflicts are easy to create at board-integration time.

Study notes: first internalize the 4-field format difference. Then read by port bank: `PTC` is heavy on trace/UART/I2C/SPI/FB; `PTD` is storage-focused; `PTE`/`PTF` mix SDHC, serial buses, framebuffer, USB, and VIU. Search for a peripheral prefix like `LPUART6_` or `SDHC1_` to map possible routing choices quickly.
