## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8196-pinfunc.h`
Purpose: MediaTek MT8196 DT binding header that enumerates pinmux selector values for GPIO0..GPIO270. Each macro encodes `MTK_PIN_NO(pin) | function` so DTS files can name alternate functions symbolically instead of hard-coding mux integers.

Important symbols/configuration: `PINMUX_GPIOx__FUNC_*` covers GPIO mode plus many peripheral modes: SPI/I2S/DMIC/UART/DP/DSI/PCIe/JTAG/clock/debug/GbE/touch-panel routes. Dependency is `dt-bindings/pinctrl/mt65xx.h`, which supplies `MTK_PIN_NO()`. Integration role is purely ABI-like: DTS pinctrl nodes include these constants, and pin controller drivers interpret the packed values.

Risks/study notes: this is mechanically generated-looking data, so maintenance risk is wrong mux numbers, duplicated semantic routes, or stale naming rather than algorithmic bugs. Notable edge case: some pins list multiple unrelated subsystems on the same function slot, so downstream DTS authors must cross-check SoC package/board wiring carefully. Good study path is grouping pins by peripheral family rather than reading linearly.

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8516-pinfunc.h`
Purpose: MT8516 pinmux binding header for DTS, same role as MT8196 but older naming style: `MT8516_PIN_<n>_<signal>__FUNC_<alt>`. It maps board-visible pin names and external interrupt aliases to mux values.

Important symbols/configuration: each define is still `MTK_PIN_NO(n) | mode`; dependency is again `dt-bindings/pinctrl/mt65xx.h`. The file exposes multifunction reuse across UART/I2S/TDM/PWM/SPI/MMC/NAND/camera/test/JTAG/antenna-selection and includes many display/camera differential input pads with only GPIO/basic-function choices.

Risks/study notes: naming preserves original pad purpose (`EINTx`, `MSDCx`, `JTMS`, etc.), which is useful for board bring-up but can obscure that many alternates are mutually exclusive across subsystems. Some pads are `GPIxx` not `GPIOxx`, indicating input-only style naming in the binding; DTS authors must not assume full GPIO capabilities from the macro name alone. Best read alongside the pinctrl driver/schema that consumes these encoded modes.

## `sources/bpf-next/arch/arm64/boot/dts/microchip/Makefile`
Purpose: Kbuild manifest for Microchip arm64 DTBs. It declares which board DTBs are built when `CONFIG_ARCH_LAN969X` or `CONFIG_ARCH_SPARX5` is enabled.

Important symbols/configuration: `dtb-$(CONFIG_...) += ...` lines are standard device-tree build hooks. Boards listed are `lan9696-ev23x71a` and several `sparx5_pcb*` variants, including eMMC variants.

Integration role: this is the build-system entry point that makes those DTS targets visible to `make dtbs`. Risks are mostly omission/typo based: missing a board here means DTS exists but never builds in normal configs; wrong filename silently breaks packaging/build expectations.

## `sources/bpf-next/arch/arm64/boot/dts/microchip/clk-lan9691.h`
Purpose: clock ID binding header for the LAN9691 DTS ecosystem. It assigns stable numeric IDs used to reference generic clocks and gate clocks from DT consumers.

Important symbols/configuration: `GCK_ID_*` IDs cover QSPI/SDMMC/MCAN/FLEXCOM/TIMER/USB refclk, while `GCK_GATE_*` covers gated clocks like `USB_DRD`, `MCRAMC`, and `HMATRIX`. Integration depends on DT clock-controller nodes and the driver agreeing on this numbering.

Risks/study notes: because IDs are part of the DT-driver contract, renumbering is ABI-breaking for DTS. The split between regular IDs and gate IDs suggests multiple clock classes exposed by one provider; downstream consumers need the correct domain-specific index.

## `sources/bpf-next/arch/arm64/boot/dts/nuvoton/Makefile`
Purpose: Kbuild manifest for Nuvoton arm64 DTBs. It conditionally builds MA35D1 and NPCM845 board blobs.

Important symbols/configuration: `CONFIG_ARCH_MA35` enables `ma35d1-*` boards; `CONFIG_ARCH_NPCM` enables `nuvoton-npcm845-evb.dtb`. Integration is standard Kbuild DT enumeration.

Risks/study notes: low logic complexity; main risk is keeping config symbol to board list mapping current as new boards are added. Useful as a quick index of supported Nuvoton reference targets in this tree slice.

## `sources/bpf-next/arch/arm64/boot/dts/nvidia/Makefile`
Purpose: build manifest for NVIDIA Tegra arm64 DTBs, including overlay-capable boards. It also enables DTC symbol generation (`-@`) for specific base DTBs so overlays can apply.

Important symbols/configuration: `DTC_FLAGS_<board> := -@` marks base trees that need phandle symbols; `dtb-$(CONFIG_ARCH_TEGRA_*_SOC)` lists supported boards across Tegra132/210/186/194/234/264. Integration role is twofold: board selection and overlay-ready compilation behavior.

Risks/study notes: overlay support is opt-in per base DTB, so forgetting a `DTC_FLAGS_*` line can break overlay workflows even if the DTB builds. The Makefile shows a transition from simple board DTBs to compound module/carrier names (`p3509-0000+p3668-0001`), which is worth noting for naming conventions and board-composition patterns.

## `sources/bpf-next/arch/arm64/boot/dts/qcom/Makefile`
Purpose: very large Qualcomm DT/DTBO build manifest for arm64. It lists base boards, overlay-only artifacts, and synthetic overlay-application test DTBs assembled from base DTB plus one or more DTBOs.

Important symbols/configuration: standard `dtb-$(CONFIG_ARCH_QCOM)` entries are mixed with `<name>-dtbs := base.dtb overlay.dtbo ...` composition variables. Patterns include EL2 overlay variants, camera/mezzanine overlays, and direct `.dtbo` export lines where the overlay itself is also built.

Integration role: this file is the authoritative build graph for Qualcomm DT targets in this subtree. Risks are naming/composition drift and accidental mismatch between generated combined DTB names and underlying overlay sets; there is also one visible oddity where `talos-evk-camera-imx577.dtbo` is added via `dtb-$(CONFIG_ARCH_QCOM)` directly, which is intentional if the overlay artifact itself should be emitted.

## `sources/bpf-next/arch/arm64/boot/dts/qcom/glymur-ipcc.h`
Purpose: DT binding header for Qualcomm Glymur IPCC mailbox client/channel IDs. It provides stable numeric identifiers for physical clients and per-domain channel endpoints.

Important symbols/configuration: `IPCC_MPROC_*` names physical processors/blocks; `IPCC_COMPUTE_L0_*`, `IPCC_COMPUTE_L1_*`, and `IPCC_PERIPH_*` describe logical mailbox spaces. Integration role is DT-to-driver ABI for mailbox controller and consumers that reference remote endpoints.

Risks/study notes: sparse numbering is significant; gaps imply hardware-defined IDs, so these values should not be compacted. Repeated role names across L0/L1/peripheral domains mean the namespace is domain-qualified, not globally unique.

## `sources/bpf-next/arch/arm64/boot/dts/qcom/kaanapali-ipcc.h`
Purpose: same class of binding as `glymur-ipcc.h`, but for the Kaanapali platform. It maps physical clients, compute-domain channels, peripheral channels, and fence IDs.

Important symbols/configuration: `IPCC_MPROC_*`, `IPCC_COMPUTE_L0_*`, `IPCC_COMPUTE_L1_*`, `IPCC_PERIPH_*`, and `IPCC_FENCE_*`. Compared with Glymur, this platform exposes DCP/CAM/CAM1 and a distinct fence namespace used for synchronization signaling.

Risks/study notes: there is a visible aliasing-looking detail where `IPCC_FENCE_CVP` and `IPCC_FENCE_CAM` are both `8`; that may be intentional hardware multiplexing, but it is the main value to scrutinize in downstream use. As with any binding header, correctness depends on exact numeric parity with firmware/hardware.

## `sources/bpf-next/arch/arm64/boot/dts/realtek/Makefile`
Purpose: Kbuild manifest for Realtek arm64 DTBs. It enumerates supported `rtd12xx/rtd13xx/rtd15xx/rtd16xx/rtd18xx/rtd19xx` board targets behind `CONFIG_ARCH_REALTEK`.

Important symbols/configuration: only `dtb-$(CONFIG_ARCH_REALTEK)` lines. Integration is simple build inclusion.

Risks/study notes: board list spans multiple SoC generations without extra grouping comments, so this acts more as a flat inventory than documentation. Low behavioral risk; high value as a support matrix snapshot.

## `sources/bpf-next/arch/arm64/boot/dts/renesas/Makefile`
Purpose: extensive Renesas DT/DTBO build manifest covering RZ/G2, R-Car Gen3/Gen4, RZ/V, RZ/T, and overlay composition tests. It mixes base boards, overlays, composed DTBs, and some per-target DTC warning tuning.

Important symbols/configuration: `dtb-$(CONFIG_ARCH_...)` lines keyed by many SoC config symbols, `<name>-dtbs := base.dtb overlay.dtbo` composition variables, and `DTC_FLAGS_r8a779g3-sparrow-hawk += -Wno-spi_bus_bridge` to suppress a specific dtc warning. The file also exports standalone overlays like `draak-ebisu-panel-aa104xd12.dtbo` under `CONFIG_ARCH_RCAR_GEN3`.

Integration role: central build graph for Renesas boards and overlay test combinations. Risks are mostly in composition correctness and config scoping; the explicit warning suppression is a signal that at least one overlay/topology combination triggers a known dtc diagnostic that is intentionally tolerated.

## `sources/bpf-next/arch/arm64/boot/dts/renesas/rzg3s-smarc-switches.h`
Purpose: board-configuration header that encodes expected positions of physical switches on the RZ/G3S SMARC module/carrier. It lets DTS include switch assumptions symbolically.

Important symbols/configuration: generic `SW_OFF`/`SW_ON`, then board defaults `SW_CONFIG2`, `SW_CONFIG3`, and `SW_OPT_MUX4` with comments documenting routing implications (eMMC vs uSD0, SD2 vs SCIF1/SSI0/IRQs, SER0 to M.2 Key E vs PMOD1). Integration role is board DTS parameterization without repeating switch-state comments.

Risks/study notes: these are compile-time assumptions about physical strap positions; if the actual board switch settings differ, the built DT may describe unreachable hardware. The comments are the real value here because they document hardware mux consequences succinctly.

## `sources/bpf-next/arch/arm64/boot/dts/rockchip/Makefile`
Purpose: large Rockchip DT/DTBO build manifest with both base DTs and explicit overlay-application tests. It covers many SoCs from PX30 through RK3588.

Important symbols/configuration: regular `dtb-$(CONFIG_ARCH_ROCKCHIP)` entries include both `.dtb` and standalone `.dtbo` outputs. A dedicated comment block explains the overlay test convention, and the bottom section uses `<test>-dtbs := <base>.dtb <overlay>.dtbo ...` to build composed DTBs that validate real-world overlay stacks.

Integration role: build inventory plus self-checking overlay composition framework. Risks/study notes: this Makefile is unusually didactic and is a good reference for how arm64 DT overlay tests are wired in Kbuild. A visible quirk is reuse of `rk3588-edgeble-neu6a-wifi.dtbo` for the `neu6b` composed target; that may be intentional cross-board reuse or something to verify.

## `sources/bpf-next/arch/arm64/boot/dts/rockchip/rk8xx.h`
Purpose: tiny DT binding header for Rockchip RK806 reset-mode property. It defines stable enum-like constants used in DTS.

Important symbols/configuration: `RK806_RESTART`, `RK806_RESET`, `RK806_RESET_NOTIFY`. Integration is direct property encoding for the PMIC/MFD driver.

Risks/study notes: minimal surface area, but numeric stability matters because DTS bakes these values. The comments indicate this is specific to `rockchip,reset-mode`, not a general PMIC mode namespace.

## `sources/bpf-next/arch/arm64/boot/dts/socionext/Makefile`
Purpose: Kbuild manifest for Socionext UniPhier arm64 boards. It groups all listed DTBs under `CONFIG_ARCH_UNIPHIER`.

Important symbols/configuration: backslash-continued single assignment with multiple `uniphier-*` targets, including `gadget0`/`gadget1` variants. Integration is straightforward board enablement.

Risks/study notes: low complexity. The `gadget` suffix variants likely reflect alternate USB role configurations, but this file itself only declares build products and not semantics.

## `sources/bpf-next/arch/arm64/boot/dts/sophgo/Makefile`
Purpose: single-target build manifest for Sophgo arm64 DTs. It enables `sg2000-milkv-duo-module-01-evb.dtb` under `CONFIG_ARCH_SOPHGO`.

Important symbols/configuration: one `dtb-$(CONFIG_ARCH_SOPHGO)` line. Integration is standard Kbuild inclusion.

Risks/study notes: low risk, but single-board manifests are easy to forget when adding follow-on variants.

## `sources/bpf-next/arch/arm64/boot/dts/sprd/Makefile`
Purpose: build manifest for Spreadtrum/Unisoc arm64 DTBs. It emits five board targets under `CONFIG_ARCH_SPRD`.

Important symbols/configuration: one multi-line `dtb-$(CONFIG_ARCH_SPRD)` assignment listing `sc9836`, `sp9860g`, `sp9863a`, `ums512`, and `ums9620` boards. Integration is standard.

Risks/study notes: flat inventory only; no overlay/test logic here. Worth noting the mix of old and newer SoC families in one bucket.

## `sources/bpf-next/arch/arm64/boot/dts/st/Makefile`
Purpose: STMicroelectronics STM32 arm64 DTB manifest. It builds four STM32MP2x reference board DTBs under `CONFIG_ARCH_STM32`.

Important symbols/configuration: one continued `dtb-$(CONFIG_ARCH_STM32)` assignment. Integration is pure target enumeration.

Risks/study notes: minimal logic; the manifest shows this subtree is only carrying DTBs, not overlays, in the visible slice.

## `sources/bpf-next/arch/arm64/boot/dts/synaptics/Makefile`
Purpose: Synaptics Berlin family DTB manifest. It builds two Berlin4CT targets under `CONFIG_ARCH_BERLIN`.

Important symbols/configuration: board split between `dmp` and `stb`. Integration is standard Kbuild.

Risks/study notes: low complexity. The “SoC Family” comment is the only grouping metadata.

## `sources/bpf-next/arch/arm64/boot/dts/tesla/Makefile`
Purpose: Tesla FSD DTB build manifest. It currently exposes only `fsd-evb.dtb` under `CONFIG_ARCH_TESLA_FSD`.

Important symbols/configuration: one continued assignment with a single target. Integration is standard.

Risks/study notes: minimal; this is effectively a build hook for the Tesla-specific DTS subtree.

## `sources/bpf-next/arch/arm64/boot/dts/tesla/fsd-pinctrl.h`
Purpose: DT binding header for Tesla FSD pinctrl properties. It defines symbolic values for pull resistors, drive strength, and mux function selection.

Important symbols/configuration: `FSD_PIN_PULL_*`, `FSD_PIN_DRV_*`, and `FSD_PIN_FUNC_*`; `FSD_PIN_FUNC_EINT`/`FSD_PIN_FUNC_F` alias the external interrupt function to `0xf`. Integration role is to keep DTS pinctrl entries readable and consistent with the Tesla/Samsung pin controller driver.

Risks/study notes: unlike MediaTek pinfunc headers, this file defines generic field values rather than per-pin mux encodings. The `FUNC_F` alias is a convenience but may obscure when a DT is selecting external interrupt mode rather than a generic alternate function.

## `sources/bpf-next/arch/arm64/boot/dts/ti/Makefile`
Purpose: large TI K3 DT/DTBO build manifest plus overlay application tests. It groups outputs by SoC family and globally enables DTC overlay symbol support.

Important symbols/configuration: `dtb-$(CONFIG_ARCH_K3)` entries cover base boards and standalone overlays; `<name>-dtbs := base.dtb overlay.dtbo ...` variables define build-time composed DTBs; final `dtb- += ...` exposes those tests when enabled; global `DTC_FLAGS := -@` turns on symbol generation for the whole subtree. Comments explain grouping by SoC and distinguish build-time tests from normal board outputs.

Integration role: this is both product manifest and overlay validation harness for TI K3 boards. Risks/study notes: because `-@` is global, TI avoids per-board flag drift seen in some other vendor trees. The long `dtb- += ...` test list is important ABI/build plumbing: forgetting to add a composed target there would keep the composition variable unused.

## `sources/bpf-next/arch/arm64/boot/dts/ti/k3-pinctrl.h`
Purpose: TI K3 DT binding helper header for pad configuration words. It provides bit positions, canonical pin state macros, wakeup/debounce settings, and SoC-specific `*_IOPAD()` encoding helpers.

Important symbols/configuration: low-level shifts such as `PULLUDEN_SHIFT`, `RXACTIVE_SHIFT`, `WKUP_EN_SHIFT`, then composed macros like `PIN_INPUT`, `PIN_OUTPUT_PULLUP`, `PIN_WKUP_EN_LEVEL_HIGH`, `PIN_GPIO_RANGE_IOPAD`. The `AM62*`, `AM64X`, `AM65X`, `J721E`, `J721S2`, `J722S`, `J784S4` `*_IOPAD(pa, val, muxmode)` macros pass masked pad offsets alongside the ORed configuration value/muxmode pair into DTS pinctrl cells.

Integration role: central abstraction layer for K3 pinctrl nodes, making DT source expressive and portable across K3 variants. Risks/study notes: this file is easy to misuse because many macros are partial bitfields intended to be ORed, not standalone values. Also, the `*_IOPAD()` macros are syntax helpers for multi-cell DT entries, so they only make sense in the binding context expected by the K3 pinctrl driver.

## `sources/bpf-next/arch/arm64/boot/dts/ti/k3-serdes.h`
Purpose: binding header for TI K3 SERDES lane mux selections. It names the numeric mux values for each lane/function combination across several SoCs.

Important symbols/configuration: grouped by SoC (`J721E`, `J7200`, `AM64`, `J721S2`, `J784S4`, `J722S`), then by SERDES instance/lane with enumerated routing options such as PCIe, USB, eDP, QSGMII, SGMII, or unused IP slots. Integration role is DT readability and stable numeric mapping for SERDES mux properties.

Risks/study notes: values are local to a specific lane, not global feature enums; `0x1` can mean entirely different functions on different lanes. The abundant `IP*_UNUSED` symbols make it clearer which mux settings intentionally disconnect a path, which is useful in board bring-up and power/peripheral conflict analysis.

## `sources/bpf-next/arch/arm64/boot/dts/toshiba/Makefile`
Purpose: Kbuild manifest for Toshiba Visconti arm64 boards. It builds two DTBs under `CONFIG_ARCH_VISCONTI`.

Important symbols/configuration: `tmpv7708-rm-mbrc.dtb` and `tmpv7708-visrobo-vrb.dtb`. Integration is standard target enumeration.

Risks/study notes: no overlay logic or special flags in this slice.

## `sources/bpf-next/arch/arm64/boot/dts/xilinx/Makefile`
Purpose: Xilinx/AMD ZynqMP and Versal Net DT/DTBO build manifest. It includes many base board DTBs and numerous composed carrier/module overlay application tests.

Important symbols/configuration: regular `dtb-$(CONFIG_ARCH_ZYNQMP)` lines for base boards and `<name>-dtbs := base.dtb overlay.dtbo` lines for composed K24/K26 starter-kit combinations. Integration role is similar to other vendor Makefiles: build inventory plus validation of overlay stacking for SOM/carrier pairings.

Risks/study notes: many productized names differ only by small suffixes (`sm` vs `smk`, `kv` vs `kr`, revA/revB), so typo risk is real. This file is a good example of overlay composition used to represent modular hardware ecosystems.

## `sources/bpf-next/arch/arm64/boot/dts/xilinx/xlnx-zynqmp-clk.h`
Purpose: clock ID binding header for ZynqMP firmware-controlled clocks. It assigns numeric IDs for PLLs, buses, peripheral refs, mux internals, and derived clocks.

Important symbols/configuration: IDs span major PLLs (`IOPLL`, `RPLL`, etc.), fabric/bus clocks, GEM/UART/SPI/I2C/CAN/USB/PL clocks, and internal mux/pre/post-divider nodes (`*_INT`, `*_PRE_SRC`, `*_POST_SRC`). Integration role is DT/firmware/clock-driver ABI when referencing clocks exposed by the ZynqMP firmware layer.

Risks/study notes: this is a large flat namespace, so numeric stability matters. Internal clock nodes and public peripheral clocks coexist; DTS authors generally need consumer-facing IDs, while driver/firmware code may use the more internal ones too.

## `sources/bpf-next/arch/arm64/boot/install.sh`
Purpose: `make install` helper for arm64 kernels. It chooses an installed filename based on whether the image is compressed and rotates previous kernel/System.map files to `.old`.

Important symbols/configuration: arguments are kernel version, image path, System.map path, and install directory. If basename of `$2` is `Image.gz` or `vmlinuz.efi`, it installs as `vmlinuz-$version`; otherwise `vmlinux-$version`. It then overwrites via `cat $2 > ...` and copies `System.map`.

Dependencies/integration: pure POSIX shell plus `basename`, `mv`, `cat`, `cp`; invoked by the kernel build/install flow. Risks/study notes: variables are unquoted, so whitespace in paths would break; there is also no validation that `$4` exists. Behavior is intentionally simple and preserves only one `.old` generation.

## `sources/bpf-next/arch/arm64/crypto/Kconfig`
Purpose: Kconfig menu for arm64 accelerated crypto algorithms, covering AES/SM4/GHASH implementations using Crypto Extensions or NEON. It exposes module/built-in choices and dependency/select wiring into the crypto subsystem.

Important symbols/configuration: `CRYPTO_GHASH_ARM64_CE`, `CRYPTO_AES_ARM64_CE_BLK`, `CRYPTO_AES_ARM64_NEON_BLK`, `CRYPTO_AES_ARM64_BS`, `CRYPTO_SM4_ARM64_*`, `CRYPTO_AES_ARM64_CE_CCM`, and SM4 CCM/GCM entries. All depend on `KERNEL_MODE_NEON`; selects pull in the appropriate crypto APIs and library primitives like `CRYPTO_LIB_AES`, `CRYPTO_LIB_GF128MUL`, `CRYPTO_LIB_AES_CBC_MACS`, or `CRYPTO_SM4`.

Integration role: this controls what the `arch/arm64/crypto/Makefile` builds and how algorithm implementations register at runtime. Risks/study notes: the dependency graph is important: e.g. bit-sliced AES selects the NEON block implementation, and AES-CCM selects the CE block implementation. Help text also documents intended instruction-set assumptions, which should match runtime feature checks in code.

## `sources/bpf-next/arch/arm64/crypto/Makefile`
Purpose: Kbuild manifest for arm64 crypto objects. It maps Kconfig symbols to composite objects and the source files that form each module/object.

Important symbols/configuration: `obj-$(CONFIG_...) += ...` selects modules such as `sm4-ce-cipher.o`, `sm4-ce.o`, `ghash-ce.o`, `aes-ce-ccm.o`, `aes-ce-blk.o`, `aes-neon-blk.o`, `aes-neon-bs.o`; corresponding `foo-y := ...` lines list glue/core object members. Integration role is direct build-system realization of `crypto/Kconfig`.

Risks/study notes: module names separate “glue” and “core” consistently, showing the usual pattern of C registration/walk logic plus assembly or low-level core code. Mismatch between Kconfig select dependencies and object requirements would surface here as unresolved symbols or missing support.

## `sources/bpf-next/arch/arm64/crypto/aes-ce-ccm-core.S`
Purpose: ARMv8 Crypto Extensions assembly core for AES-CCM encrypt/decrypt. It performs combined counter-mode payload processing and CBC-MAC maintenance using NEON/AES instructions.

Important symbols/configuration: macros `load_round_keys`, `dround`, `aes_encrypt`, and `aes_ccm_do_crypt` implement the hot path. Exported entry points are `ce_aes_ccm_encrypt` and `ce_aes_ccm_decrypt`; `ce_aes_ccm_crypt_tail` handles partial trailing blocks with a permutation table in `.rodata`. The code uses `aese`/`aesmc`, stores MAC state in `v0`, counter block in `v1`, and supports an optional `final_iv` path for tag finalization.

Dependencies/integration: includes `linux/linkage.h` and `asm/assembler.h`; called from the C glue with round keys, rounds, MAC buffer, mutable counter IV, and optional final IV. Risks/study notes: tail handling is the tricky part, especially the endian-sensitive counter updates and partial-block permutation logic. The control flow also relies on the final round key cancellation property in CCM tag processing, which is subtle but documented in comments.

## `sources/bpf-next/arch/arm64/crypto/aes-ce-ccm-glue.c`
Purpose: C glue layer that exposes AES-CCM as a Linux AEAD algorithm backed by the assembly core. It handles key setup, IV/CTR formatting, AAD MACing, scatterwalk/skcipher walking, and tag verification.

Important symbols/configuration: `num_rounds()`, `ccm_setkey()`, `ccm_setauthsize()`, `ccm_init_mac()`, `ce_aes_ccm_auth_data()`, `ccm_calculate_auth_mac()`, `ccm_encrypt()`, `ccm_decrypt()`, and `ccm_aes_alg`. It depends on `crypto_aes_ctx`, `ce_aes_expandkey`, `ce_aes_mac_update`, `skcipher_walk_aead_*`, scatterwalk helpers, and `scoped_ksimd()` for safe SIMD use in kernel context.

Integration role: registers `ccm(aes)` with priority 300 if CPU feature `AES` is present. Risks/study notes: correctness hinges on IV formatting (`L` field validation, message length encoding), AAD length-tag encoding, and final tag compare with `crypto_memneq`. One visible policy choice is that `setauthsize` accepts any even size `>= 4`; upper bound is enforced structurally by `maxauthsize = AES_BLOCK_SIZE`.

## `sources/bpf-next/arch/arm64/crypto/aes-glue-ce.c`
Purpose: thin build-time variant wrapper that enables the generic AES glue code for ARMv8 Crypto Extensions. It sets `USE_V8_CRYPTO_EXTENSIONS` then includes `aes-glue.c`.

Important symbols/configuration: the only symbol effect is the preprocessor define, which changes names, priority, feature gating, and implementation function bindings inside `aes-glue.c`. Integration role is code reuse without duplicating the generic skcipher plumbing.

Risks/study notes: this inclusion-based pattern means changes to `aes-glue.c` affect both CE and NEON variants; variant-specific assumptions must remain fully preprocessor-guarded.

## `sources/bpf-next/arch/arm64/crypto/aes-glue-neon.c`
Purpose: thin build-time wrapper for the NEON AES variant. It includes `aes-glue.c` without defining `USE_V8_CRYPTO_EXTENSIONS`.

Important symbols/configuration: absence of the define selects `MODE="neon"`, lower priority, and NEON-named implementation symbols inside the shared source. Integration is symmetric with the CE wrapper.

Risks/study notes: same inclusion-based maintenance tradeoffs as the CE wrapper. Any generic change must remain valid for both instruction-set backends.

## `sources/bpf-next/arch/arm64/crypto/aes-glue.c`
Purpose: shared skcipher glue for arm64 AES implementations, instantiated once for Crypto Extensions and once for NEON. It registers ECB/CBC/CTR/XCTR/XTS plus CTS-CBC and ESSIV-CBC-SHA256, and bridges Linux skcipher requests to low-level AES routines.

Important symbols/configuration: variant selection via `USE_V8_CRYPTO_EXTENSIONS` sets `MODE`, `PRIO`, `aes_*` backend symbol aliases, module description, and CE runtime gating. Core pieces are `skcipher_aes_setkey()`, `xts_set_key()`, `essiv_cbc_set_key()`, mode-specific encrypt/decrypt walkers, `aes_algs[]`, `aes_init()`, and `aes_exit()`. It uses `scoped_ksimd()`, scatterwalk/skcipher walking, `xts_verify_key()`, and `sha256()` to derive ESSIV salt material.

Integration role: this is the central arm64 AES registration layer used by both `aes-glue-ce.c` and `aes-glue-neon.c`. Risks/study notes: the hard parts are split-request handling for CTS/XTS tails, partial-block handling for CTR/XCTR, and keeping feature/priority behavior consistent between CE and NEON builds. The conditional module aliases also matter: when bit-sliced AES is enabled, some aliases are withheld from the NEON block implementation to avoid algorithm registration conflicts.
