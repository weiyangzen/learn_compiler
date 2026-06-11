## `sources/bpf-next/include/dt-bindings/clock/nvidia,tegra264.h`
Purpose: device-tree clock ID ABI for Tegra264; consumers pass these numeric IDs to the Tegra clock controller driver. Symbols cover a very large SoC-wide namespace: PLLs, NAFLLs, display/SOR/DP paths, audio/I2S, EQOS/MGBE, UFS/MPHY/XUSB, PCIe lane clocks, GPU, BPMP/AON, and reset-adjacent reference clocks. Dependency/integration: included by Tegra264 DTS/DTSI and matching clock driver code, so numeric stability matters more than naming polish. Risks/study notes: there is a numbering gap from `449` to `459`, which may be intentional reserve space but is worth checking against the driver; this file is effectively the public ABI for all Tegra264 clock specifiers.

## `sources/bpf-next/include/dt-bindings/clock/nxp,imx94-clock.h`
Purpose: minimal DT clock binding header for i.MX94 display mix. It exposes only two IDs, one selector (`IMX94_CLK_DISPMIX_CLK_SEL`) and one gate (`IMX94_CLK_DISPMIX_LVDS_CLK_GATE`), both numbered `0` in separate logical groups, implying different provider cells or subdomains rather than one flat namespace. Integration depends on the corresponding i.MX94 clock provider interpreting the group context correctly. Risk/study note: extremely small surface suggests early or partial binding coverage; reusing `0` across groups is safe only if the driver separates these tables.

## `sources/bpf-next/include/dt-bindings/clock/nxp,imx95-clock.h`
Purpose: DT clock IDs for several i.MX95 sub-block providers rather than one monolithic controller. Important groups are `VPUBLK`, `CAMBLK`, `DISPMIX` gate/divider/selector IDs, and `NETCMIX` RMII clocks; each group restarts at `0`, so the namespace is segmented by provider/subnode. Integration role: DTS nodes for video, camera, display, and networking reference these constants when wiring clock consumers to the relevant controller slice. Risk/study note: readers should track group boundaries closely because identical integers mean different things in different blocks.

## `sources/bpf-next/include/dt-bindings/clock/omap4.h`
Purpose: OMAP4 DT binding constants mapping CM module register offsets to compact clock-control indices. Core symbols are `OMAP4_CLKCTRL_OFFSET`, `OMAP4_CLKCTRL_INDEX(offset)`, the separate secure-domain base `OMAP4_L4_SECURE_CLKCTRL_OFFSET`, and many per-module `*_CLKCTRL` entries for MPU, ABE, L3/L4 buses, USB, MMC, IVA, DSS, GPU, and secure accelerators. Integration: OMAP clock drivers/DTS use these derived indices to address `clkctrl` entries in TI clock data. Risk/study note: values are offset-derived rather than arbitrary IDs, so any consumer must preserve the exact base-offset arithmetic.

## `sources/bpf-next/include/dt-bindings/clock/omap5.h`
Purpose: OMAP5 equivalent of the OMAP4 `clkctrl` index map. It defines offset-to-index macros and module-specific indices across MPU/DSP/ABE/L3/L4/EMIF/IVA/DSS/GPU/L3INIT/WKUPAON plus a separate secure-clock offset range. Integration role is the same: DTS and clock driver tables agree on register-derived indices instead of raw register addresses. Risk/study note: close similarity to OMAP4 makes copy/paste mistakes plausible, especially around renamed blocks (`L3_MAIN_2_GPMC`, `DMA_CRYPTO`, SATA, USB OTG SS).

## `sources/bpf-next/include/dt-bindings/clock/pistachio-clk.h`
Purpose: flat DT binding namespace for the Pistachio SoC clock tree, covering PLLs, fixed-factor clocks, gates, dividers, muxes, and separate peripheral/system/external gate domains. Important symbols include category-separated numeric ranges, `CLK_NR_CLKS`, `PERIPH_CLK_NR_CLKS`, `SYS_CLK_NR_CLKS`, and `EXT_CLK_NR_CLKS`, which likely size provider arrays. Integration: consumers refer to these IDs while the clock driver maps them onto multiple logical controller tables. Risk/study note: one header serves several subdomains, so the grouping comments are part of the ABI documentation and should be preserved exactly.

## `sources/bpf-next/include/dt-bindings/clock/px30-cru.h`
Purpose: Rockchip PX30 CRU binding constants for clocks and soft resets. Important symbols span PLL/core clocks, special clocks (`SCLK_*`), bus clocks (`ACLK/HCLK/PCLK`), PMU clocks, and a very large `SRST_*` reset namespace. Integration role: DTS uses these IDs with Rockchip CRU/reset controller providers; driver array ordering must match every integer exactly. Risk/study note: this mixes clock IDs and reset IDs in one header, so provider context matters; sparse numbering and split PMU/main domains are worth tracking during driver review.

## `sources/bpf-next/include/dt-bindings/clock/pxa-clock.h`
Purpose: simple PXA2xx/PXA3xx-era clock ID enumeration for DT consumers. Symbols are a flat list of peripheral and functional clocks (`CLK_I2C`, `CLK_MMC`, `CLK_USB`, etc.) terminated by `CLK_MAX`, with `CLK_NONE` as an explicit null-like entry. Integration: PXA clock drivers can expose a small integer namespace without offset math or subdomains. Risk/study note: names reflect multiple SoC generations (`PXA300_GCU`, `PXA320_GCU`), so not every ID necessarily exists on every chip variant.

## `sources/bpf-next/include/dt-bindings/clock/qcom,apss-ipq.h`
Purpose: Qualcomm APSS/IPQ6018 CPU-cluster clock IDs. It exposes a tiny namespace for alias/core clocks and PLL sources: `APCS_ALIAS0_*`, `APSS_PLL_EARLY`, `APSS_SILVER_*`, and `L3_*`. Integration: DTS and APSS clock drivers use these IDs for CPU and L3 clock voting/config. Risk/study note: this is a narrow provider-specific ABI, so the distinction between source clocks and post-branch core clocks is the main thing to study.

## `sources/bpf-next/include/dt-bindings/clock/qcom,camcc-sc7180.h`
Purpose: camera clock-controller binding for SC7180. It defines clock IDs for PLLs, bus clocks, CSI/CSIPHY timers, ICP, IFE/IPE/BPS/JPEG/LRME/MCLK blocks, plus separate power-domain (`*_GDSC`) and reset (`*_BCR`) IDs. Integration: camera DTS nodes and CAM_CC driver tables share this ABI. Risk/study note: there are three parallel namespaces in one file; consumers must know whether a specifier expects a clock, reset, or power-domain index.

## `sources/bpf-next/include/dt-bindings/clock/qcom,camcc-sc7280.h`
Purpose: SC7280 CAM_CC binding, broader than SC7180 with more PLL outputs, five CSIPHY timers, three IFE blocks, two IFE-lite blocks, six MCLKs, sleep/XO clocks, and six GDSCs. Integration is the same Qualcomm camera pattern: flat numeric IDs consumed by CAM_CC and camera nodes. Risk/study note: many names differ only by instance number, so array-order mistakes are easy; this file omits resets, unlike some other CAM_CC headers.

## `sources/bpf-next/include/dt-bindings/clock/qcom,camcc-sdm845.h`
Purpose: SDM845 CAM_CC binding. It enumerates clocks for BPS/CAMNOC/CCI/ICP/IFE/IPE/JPEG/LRME/MCLK and four PLLs, plus reset IDs (`TITAN_CAM_CC_*_BCR`) and GDSCs for the Titan camera subsystem. Integration: SDM845 camera DT nodes use these constants when referencing CAM_CC clocks and power domains. Risk/study note: naming uses the older `TITAN_CAM_CC_*` reset prefix while clocks use `CAM_CC_*`, so cross-referencing code should not assume consistent prefixes.

## `sources/bpf-next/include/dt-bindings/clock/qcom,camcc-sm8250.h`
Purpose: SM8250 CAM_CC binding with expanded CSI/CSIPHY/IFE/IPE/SBI coverage and more PLL outputs. Important symbols include separate clocks for six CSIPHY timers, IFE-lite buses, `CAM_CC_SBI_*`, resets for BPS/ICP/IFE/IPE/SBI, and six GDSCs. Integration: ties SM8250 camera nodes to the clock/reset/power-domain controller ABI. Risk/study note: `BPS_GDSC`/`IFE_*_GDSC` naming is generic, so provider context is required to avoid confusion with other files.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-qcm2290.h`
Purpose: display clock-controller binding for QCM2290. It provides one PLL plus MDSS AHB/byte/esc/mdp/pclk/vsync/sleep/XO clocks, one GDSC (`MDSS_GDSC`), and one core reset. Integration: MDSS/display DTS nodes use these flat IDs with the DISP_CC provider. Risk/study note: small footprint implies a comparatively simple display pipeline; clocks are split into source, divider, and branch forms.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sc7180.h`
Purpose: SC7180 DISP_CC binding. It adds DP auxiliary/crypto/link/pixel clocks, RSCC clocks, rotator clocks, a PLL even output, plus two resets and one MDSS GDSC. Integration: display and DP nodes consume these constants against the SC7180 DISP_CC driver. Risk/study note: several DP clocks come in source/divider/interface variants, so reviewing the downstream driver’s parent relationships is important.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sc7280.h`
Purpose: SC7280 DISP_CC binding with both DP and eDP paths, MDP/rotator/RSCC/sleep/XO clocks, and one power domain. Important symbols show a richer output pipeline: `MDSS_DP_*`, `MDSS_EDP_*`, `BYTE0`, `PCLK0`, and `VSYNC`. Integration: shared ABI for SC7280 display driver and DTS. Risk/study note: unlike some older Qualcomm files, the power-domain name is `DISP_CC_MDSS_CORE_GDSC`, which is more explicit and helps avoid global-name collisions.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sc8280xp.h`
Purpose: large SC8280XP DISP_CC binding for multi-output display. It defines three PLLs and many DPTX0-3, dual-byte, dual-esc, dual-pclk, and `MDP1`/`ROT1` clocks, plus two GDSCs and two resets. Integration: supports a multi-DisplayPort/eDP capable MDSS topology via one flat binding namespace. Risk/study note: this is one of the denser display ABI headers; pay attention to duplicated per-link patterns and the extra `MDSS_INT2_GDSC`.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sdm845.h`
Purpose: SDM845 display clock binding. It covers MDSS AHB/AXI, dual byte/esc/pclk, DP aux/crypto/link/pixel, rotator/RSCC/vsync, one PLL, one reset, and one GDSC. Integration follows the standard Qualcomm DISP_CC pattern. Risk/study note: compared with later chips there is no explicit sleep/XO clock exposure, so driver expectations should stay SoC-specific.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm6125.h`
Purpose: SM6125 DISP_CC binding for a smaller MDSS/DP configuration. It exposes one PLL, MDSS byte/DP/esc/mdp/pclk/rot/vsync/XO clocks, one core reset, and `MDSS_GDSC`. Integration: used by display nodes for clock lookup only; no RSCC reset/power split appears here. Risk/study note: missing divider-clock IDs seen on related SoCs means driver code must not assume one common table layout across chips.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm6350.h`
Purpose: SM6350 DISP_CC binding. It resembles SC7180/SM6125 but includes DP link divider, RSCC clocks, sleep clock, and a pair of resets. Integration role is the same Qualcomm display ABI. Risk/study note: this header is compact but still separates source, divider, and branch clocks; consumers should use the exported branch IDs, not infer parent/source IDs.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm8150.h`
Purpose: display binding for SM8150. It enumerates dual-byte, dual-esc, dual-pclk, DP plus EDP clocks, two PLLs, RSCC reset, and a single `MDSS_GDSC`. Integration: MDSS/DP/eDP nodes depend on this exact numbering. Risk/study note: the include guard names mention `SM8250` even though the filename is `sm8150`, which is harmless if unique in this translation unit but is worth noticing during header hygiene review.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm8250.h`
Purpose: SM8250 DISP_CC binding. The symbol set is identical in structure to the SM8150 file shown here: dual-byte/DP/eDP/MDP/rot/RSCC clocks, two PLLs, resets, and `MDSS_GDSC`. Integration is direct with the SM8250 display clock driver. Risk/study note: because SM8150 and SM8250 headers look nearly identical, SoC mismatches are easy during DTS authoring.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm8350.h`
Purpose: SM8350 DISP_CC binding, again exposing the same broad MDSS/DP/eDP clock set as the two previous files. Integration role is unchanged: stable numeric ABI for display nodes and DISP_CC driver tables. Risk/study note: the include guard also says `SM8250`, mirroring the `sm8150` header; that copy-forward artifact is a useful clue when auditing for accidental divergence.

## `sources/bpf-next/include/dt-bindings/clock/qcom,dsi-phy-28nm.h`
Purpose: minimal binding for 28nm Qualcomm DSI PHY clocks. It exports just two IDs: `DSI_BYTE_PLL_CLK` and `DSI_PIXEL_PLL_CLK`, the two common outputs other display nodes consume. Integration: used where the DSI PHY is itself a clock provider rather than only a PHY block. Risk/study note: tiny ABI surface means any numbering change would immediately break panel/display consumers.

## `sources/bpf-next/include/dt-bindings/clock/qcom,eliza-dispcc.h`
Purpose: Eliza platform DISP_CC binding with a very broad display fabric: multiple PLLs, ESYNC clocks, four DPTX pipelines, HDMI clocks, MDP/RSCC/PCLK/VSYNC clocks, sleep/XO/OSC clocks, and two MDSS GDSCs. Integration: this is the display-facing ABI for a high-end Qualcomm display subsystem with DP, HDMI, and multi-pipe support. Risk/study note: a large number of similarly patterned DPTX symbols makes automated diffing against the driver worthwhile; core and `INT2` resets/GDSCs indicate multiple power islands.

## `sources/bpf-next/include/dt-bindings/clock/qcom,eliza-gcc.h`
Purpose: Eliza GCC binding covering the main global clock controller. It includes clocks for camera/display/GPU/PCIe/PDM/QUPv3/SDCC/UFS/USB/video, eight power domains, and many block and clock-areset IDs. Integration: this single header is the ABI anchor for many subsystem DTS nodes because GCC is the central provider for shared fabric and peripheral clocks. Risk/study note: multiple namespaces coexist (clocks, GDSCs, resets); some reset names are clock-assert resets rather than whole-block BCRs, so semantics must be read literally.

## `sources/bpf-next/include/dt-bindings/clock/qcom,eliza-tcsr.h`
Purpose: TCSR clock-reference enable binding for Eliza. It exports only six enable-style IDs for HDMI, two PCIe refs, UFS, USB2, and USB3. Integration: unlike GCC/DISP_CC, this likely controls reference-clock gating bits in the TCSR block rather than a full programmable clock tree. Risk/study note: these are effectively boolean refclock controls but still carried through the generic clock binding ABI.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-apq8084.h`
Purpose: APQ8084 GCC binding with a very large flat namespace for PLLs, source clocks, branch clocks, and a few GDSCs. Important symbol families cover BLSP, CE, QDSS, DDR/BIMC, SATA, SDCC, USB/UFS, PCIe, TSIF, RPM/SPMI, and many NOC timeout clocks. Integration: central ABI for APQ8084 global clocks used across nearly all DTS peripherals. Risk/study note: this older Qualcomm style mixes roots and branches densely without separate reset definitions in the excerpt, so careful distinction between `*_CLK_SRC` and `GCC_*` branches matters.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq4019.h`
Purpose: IPQ4019 GCC binding for clocks and resets. It exposes Wi-Fi, BLSP, crypto, ESS, PCIe, SDCC, USB, and FEPLL-derived clocks, followed by a large reset namespace including Wi-Fi core/radio resets and block BCRs. Integration: board DTS files use the clocks while Wi-Fi/PCIe/USB/platform code may also consume the reset IDs. Risk/study note: the header uses a permissive non-SPDX license block and mixes clock and reset numbering in one file, so provider type must be explicit at call sites.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq5018.h`
Purpose: IPQ5018 GCC clock binding with PLL roots, BLSP, crypto, GMAC, LPASS/Q6, PCIe, QDSS, QPIC, SDCC, UBI, UNIPHY, USB, and WCSS-related clocks. Integration: this is a pure clock namespace in the provided content; no resets/GDSCs appear here. Risk/study note: networking-heavy clocks (`GMAC*`, `UNIPHY*`, `UBI0*`) dominate, so when studying drivers, match these IDs to NSS/ethernet data paths rather than generic peripheral logic.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq6018.h`
Purpose: IPQ6018 GCC binding with extensive NSS, UBI, UNIPHY, USB, BLSP, QDSS, ADSS, WCSS, LPASS, and storage clock coverage. Important symbols span source clocks, branch clocks, and a smaller set of specialty clocks like `GCC_SDCC1_ICE_CORE_CLK` and many WCSS/Q6 debug clocks. Integration role: central clock ABI for router-class SoC blocks. Risk/study note: networking and accelerator clocks dominate; the file interleaves functional families heavily, so grouping by prefix is the easiest way to study it.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq806x.h`
Purpose: older IPQ806x GCC binding with a massive flat list of fabric, GSBI, USB, SATA, GMAC, UBI32, PLL, and debug clocks. Integration: DTS consumers and GCC driver tables use these IDs directly with little namespace segmentation. Risk/study note: this style predates the more structured modern headers, so many symbols are fabric-internal clocks; treating every ID as a consumer-facing peripheral clock would be misleading.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq8074.h`
Purpose: IPQ8074 GCC binding for BLSP, PCIe, USB, SDCC, NSS/UBI/UNIPHY, crypto, GP clocks, plus a very large reset namespace and two USB GDSCs. Integration: important for networking SoC bring-up because many NSS, port RX/TX, MAC, and UNIPHY clocks are global-controller provided. Risk/study note: reset IDs include both BCRs and finer-grained ARES/clamp controls, so not all reset constants imply full peripheral reset semantics.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-mdm9607.h`
Purpose: MDM9607 GCC binding for modem-focused Qualcomm hardware. It includes PLLs, BLSP, crypto, SDCC, USB HS/HSIC, BIMC/APSS clocks, and a short reset list. Integration: used by DT nodes for low-end modem/IoT platforms where GCC still fronts most peripherals. Risk/study note: compared with AP-class SoCs the namespace is smaller and more communications-centric; note the separate `GCC_MSS_RESTART` reset semantic.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-mdm9615.h`
Purpose: MDM9615 GCC binding with extensive fabric, GSBI, USB, SATA, modem-subsystem, CE, RPM, and PLL clocks. Integration: acts as the global numeric ABI for a mixed application/modem platform. Risk/study note: very old Qualcomm layout with many fabric/internal clocks and little grouping; studying prefix families (`MSS_`, `GSBI`, `USB_`, `SFAB/AFAB/DFAB`) is the only practical way to navigate it.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8660.h`
Purpose: MSM8660 GCC binding, similar generation to MDM9615 but targeted at MSM application SoCs. It exports a broad fabric/peripheral/GSBI/USB/RPM/PLL clock namespace with no reset/GDSC section in the visible excerpt. Integration: kernel drivers and DTS use these IDs to request branches from the legacy GCC provider. Risk/study note: names like `AFAB/SFAB/DFAB/CFPB` are topology-specific and are key to understanding old Qualcomm interconnect clocking.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8909.h`
Purpose: MSM8909 GCC binding that separates PLLs, RCGs, voteable clocks, branches, resets, and power domains. Important blocks are BLSP, CAMSS, MDSS, Oxili GPU, SDCC, USB HS, Venus, and Ultaudio. Integration: newer than the earliest Qualcomm headers, it gives clearer subgrouping for driver array construction. Risk/study note: the same functional block appears in several categories (`*_CLK_SRC`, vote clocks, branches), so consumer nodes should usually bind only the branch IDs.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8916.h`
Purpose: MSM8916 GCC binding covering camera, display, crypto, Oxili GPU, SDCC, USB HS, Venus, and Ultaudio plus GDSC indices. It mixes PLL/source clocks and branch clocks in one flat list, with notable CAMSS richness for a low-end SoC. Integration: shared ABI for many subsystem DTS nodes on 8916-family boards. Risk/study note: only GDSCs are defined in the shown content, so reset control likely lives elsewhere; the `GCC_*_TBU/TCU` entries matter for SMMU-interfaced blocks.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8917.h`
Purpose: MSM8917/MSM8937-family GCC binding with clocks, a small reset block, and GDSCs. Important symbols cover BLSP1/2, CAMSS with up to CSI2/VFE1, MDSS, Oxili, Venus, SDCC, USB HS, plus MSM8937-specific extra display and BLSP clocks appended at the end. Integration: one header serves baseline MSM8917 and extended MSM8937 variants. Risk/study note: the appended variant-specific IDs make SoC matching important; code must not assume every constant exists on every derivative.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8939.h`
Purpose: MSM8939 GCC binding, structurally close to MSM8916 but with added GPLLs, second display byte/pclk paths, USB FS clocks, CSI2, and split Venus core GDSCs. Integration: provides clock and power-domain IDs for camera/display/multimedia/peripheral nodes. Risk/study note: several blocks gained second instances relative to 8916, so comparing the two headers is a good way to understand the SoC delta.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8953.h`
Purpose: MSM8953 GCC binding with APC droop-detector clocks, richer camera, dual-byte display, USB3, Oxili CX/GX split, SDCC ICE, and multiple GDSCs. Integration: central ABI for mid-range multimedia/peripheral clocking plus a small reset namespace. Risk/study note: this file mixes core clocks with power/voltage-monitor related clocks (`RBCPR`, droop detectors), so not every ID feeds a conventional peripheral bus.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8960.h`
Purpose: MSM8960 GCC binding, another early Qualcomm flat namespace with extensive fabric, modem, GSBI, USB, SATA, PLL, and debug clocks. Integration role mirrors MDM9615/MSM8660: DTS and the legacy GCC driver use these integers directly. Risk/study note: because the list is almost entirely clocks with no explicit subgroup comments beyond naming, semantic interpretation depends heavily on Qualcomm naming conventions.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8974.h`
Purpose: MSM8974 GCC binding with a very large set of PLL/source/branch clocks and one USB HS/HSIC GDSC. Important groups include BLSP1/2, CE, QDSS, BIMC/DDR, SDCC, USB/UFS/SATA, RPM/SPMI, PCIE, and many sleep-enable variants at the end. Integration: broad SoC-wide ABI for nearly every subsystem clock consumer. Risk/study note: the `_SLEEP_ENA` entries are easy to misread as ordinary clocks; they likely represent special clock-source enable controls rather than branches usable by generic consumers.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8976.h`
Purpose: MSM8976 GCC binding with a mix of direct branch clocks, source clocks, resets, and multimedia GDSCs. It is especially camera/display/GPU heavy, adding explicit `GFX3D_*` clocks and both functional and source IDs for CAMSS/MDSS/VENUS/USB/SDCC. Integration: used by GCC, multimedia, and consumer DTS nodes on this SoC family. Risk/study note: branch clocks are listed before many of their corresponding source IDs, so array order is not grouped semantically; resets use `RST_*` names rather than `GCC_*_BCR`.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8994.h`
Purpose: MSM8994 GCC binding focused on BLSP, PCIe, SDCC, USB3, UFS, TSIF, and a handful of shared clocks/GDSCs/resets. Integration: DTS consumers use it for global peripheral clocks while power domains expose `PCIE_*`, `USB30`, and `UFS` GDSCs. Risk/study note: this file is much smaller than later 8996-era GCC headers; it primarily exposes externally relevant clocks, not the full internal fabric map.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8996.h`
Purpose: MSM8996 GCC binding with a very large central namespace spanning interconnect/fabric clocks, USB2/3, SDCC, BLSP1/2, PCIe0-2, UFS, AGGRE NOCs, HMSS/APSS-related clocks, QSPI, and many resets/GDSCs. Integration: core SoC clock ABI for nearly every subsystem and several voteable/power-managed domains. Risks/study notes: multiple logically distinct blocks are present in one file (clocks, resets, GDSCs), and some constants describe interconnect or reference clocks rather than consumer branches; the GDSC list includes HLOS vote domains, so power control is not purely peripheral-centric.
