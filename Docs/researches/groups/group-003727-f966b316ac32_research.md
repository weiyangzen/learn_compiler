## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-dispcc.h`
Purpose: SM8650 display clock-controller ABI IDs. Key symbols: `DISP_CC_MDSS_*` clocks for AHB/byte/DPTX/MDP/PCLK/VSYNC, three resets, two GDSCs. Dependencies: none. Integration: DTS and DISP_CC drivers must agree on these numeric IDs. Risks/study: IDs are positional ABI; the include guard still says `SM8550`, which is a visible copy/paste maintenance risk.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-gcc.h`
Purpose: SM8650 global clock-controller ID map for major SoC fabrics and peripherals. Key symbols: `GCC_*` clocks spanning camera/display/GPU/PCIe/QUP/UFS/USB/video, reset IDs, and power-domain IDs. Dependencies: none. Integration: central binding used by many DT nodes referencing GCC-managed clocks/resets/GDSCs. Risks/study: very dense flat numbering makes off-by-one mistakes expensive; consumers must preserve exact family ordering.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-gpucc.h`
Purpose: SM8650 GPU clock-controller binding. Key symbols: CX/GX clock IDs, GMU/GFX3D/hub/pll/sleep clocks, and two GDSC IDs. Dependencies: none. Integration: GPU DT nodes and GPU_CC driver share these indices. Risks/study: no reset IDs here, only clocks and power domains; compare CX/GX split against later SM8750/X1E layouts.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-tcsr.h`
Purpose: tiny binding for TCSR clock-reference enable signals on SM8650. Key symbols: `TCSR_*_CLKREF_EN` for PCIe/UFS/USB2/USB3. Dependencies: none. Integration: board DTS uses these as controllable reference gates rather than frequency-producing clocks. Risks/study: minimal namespace, but still ABI-stable numbering.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-videocc.h`
Purpose: SM8650 video clock binding layered on SM8450. Key symbols: adds `VIDEO_CC_MVS{0,1}{,C}_SHIFT_CLK`, `VIDEO_CC_XO_CLK_SRC`, and `VIDEO_CC_XO_CLK_ARES`. Dependencies: `#include "qcom,sm8450-videocc.h"`. Integration: extends an older ABI rather than redefining the whole block. Risks/study: correctness depends on inherited SM8450 numbering staying unchanged; added IDs start after the imported base range.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-cambistmclkcc.h`
Purpose: SM8750 camera BIST master-clock controller binding. Key symbols: eight `MCLK{0..7}` outputs and sources, plus `PLL0` and sleep clocks. Dependencies: none. Integration: specialized camera test/bring-up clock block, separate from main `CAM_CC`. Risks/study: narrow purpose but many near-identical IDs, so channel/source pairing is the main review target.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-camcc.h`
Purpose: SM8750 camera clock-controller ABI. Key symbols: large `CAM_CC_*` set for CAMNOC, CCI, CSI/CSID/CSIPHY, ICP, IFE-lite, IPE, JPEG, OFE, TFE, multiple PLLs, six GDSCs, and eight resets. Dependencies: none. Integration: camera pipeline DT nodes depend on these IDs for both functional and fabric clocks. Risks/study: heavy subsystem fan-out means channel naming and fast-AHB vs main-clock distinctions matter.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-dispcc.h`
Purpose: SM8750 display clock binding. Key symbols: expands MDSS/DPTX families with `ESYNC*`, `PCLK2`, `OSC`, and `PLL2`, plus resets and two GDSCs. Dependencies: none. Integration: newer display topology than SM8650, especially around sync/pixel output resources. Risks/study: same flat ABI hazard as other QCOM headers; compare extra sync and oscillator paths to SM8650 for deltas.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-gcc.h`
Purpose: SM8750 GCC binding for top-level clocks, resets, and power domains. Key symbols: camera/display/EVA/GPU/PCIe/QUP/UFS/USB/video clocks, six GDSCs, and reset lines including EVA and AXI aresets. Dependencies: none. Integration: global source of clock/reset IDs for broad DT coverage. Risks/study: notable topology changes versus SM8650 include EVA block, reduced PCIe count, and renamed GPU fabric clocking.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-gpucc.h`
Purpose: SM8750 GPU_CC binding. Key symbols: AHB/CB/CX/GX/hub/pll/sleep clocks, one `GPU_CC_CX_GDSC`, and seven reset IDs. Dependencies: none. Integration: adds reset ABI absent from SM8650 GPU header and exposes more hub/AHB FF detail. Risks/study: only one power-domain ID is exported here, so GX power handling likely moved or is implicit elsewhere.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-tcsr.h`
Purpose: SM8750 TCSR reference-enable binding. Key symbols: four `CLKREF_EN` IDs for PCIe, UFS, USB2, USB3. Dependencies: none. Integration: very small sideband clock-control ABI. Risks/study: compared with SM8650, this drops extra PCIe/UFS-pad distinctions, so board DTS must match the newer simplification.

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-videocc.h`
Purpose: standalone SM8750 video clock-controller binding. Key symbols: AHB/MVS0/MVS0C clock tree, one PLL, sleep/XO clocks, two GDSCs, and reset/areset IDs. Dependencies: none. Integration: full replacement style, unlike SM8650’s incremental header. Risks/study: only `MVS0`/`MVS0C` are present, so consumers should not assume earlier multi-engine naming patterns.

## `sources/bpf-next/include/dt-bindings/clock/qcom,turingcc-qcs404.h`
Purpose: small binding for the QCS404 Turing/Q6 wrapper clocks. Key symbols: five Q6SS/wrapper AHB/AON clock IDs. Dependencies: none. Integration: DSP-related DT nodes can reference these clocks without encoding raw integers. Risks/study: no resets or power domains; sparse scope suggests this is an auxiliary controller, not a full clock tree.

## `sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sc7180.h`
Purpose: SC7180 video clock binding. Key symbols: `VIDEO_PLL0`, Venus/VCODEC AXI/core clocks, XO clock, and two GDSCs. Dependencies: none. Integration: older Venus-centric naming, simpler than later MVS-based Qualcomm video blocks. Risks/study: no reset IDs exported here, so reset control is outside this header or not modeled.

## `sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sc7280.h`
Purpose: SC7280 video clock binding. Key symbols: `IRIS`/`MVS0`/`MVSC` clocks, sleep/XO clocks, and two power domains. Dependencies: none. Integration: transitional naming between Venus and later MVS-heavy layouts. Risks/study: IDs mix source and functional clocks closely; consumers must distinguish fabric vs engine paths.

## `sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sdm845.h`
Purpose: SDM845 video clock/reset/GDSC binding. Key symbols: APB/AT/QDSS/VCODEC/VENUS clocks, `VIDEO_PLL0`, four resets, and three GDSCs. Dependencies: none. Integration: older but fuller ABI, covering both debug/trace and video engines. Risks/study: unlike newer headers, some clocks are “registers” rather than functional outputs, reflecting older driver conventions.

## `sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sm8150.h`
Purpose: SM8150 video clock binding. Key symbols: `IRIS`, `MVS0`, `MVS1`, `MVSC`, one PLL, five resets, and three GDSCs. Dependencies: none. Integration: bridge generation between Venus-style and later richer MVS clock trees. Risks/study: sparse clock list means driver-side derived clocks likely exist elsewhere; only visible ABI should be used.

## `sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sm8250.h`
Purpose: SM8250 video clock/reset/GDSC binding. Key symbols: `MVS0/MVS1` source/divider clocks, `MVS0C/MVS1C`, two PLLs, seven reset IDs, and four GDSCs. Dependencies: none. Integration: more explicit divider/source modeling than SM8150. Risks/study: reset names are CVP-prefixed while clocks are generic MVS names, so subsystem ownership should be checked carefully.

## `sources/bpf-next/include/dt-bindings/clock/qcom,x1e80100-camcc.h`
Purpose: X1E80100 camera clock-controller ABI. Key symbols: BPS/CAMNOC/CCI/CPAS/CSI/ICP/IFE/IPE/JPEG/MCLK/SFE/PLL clocks, six GDSCs, and six resets. Dependencies: none. Integration: laptop-class camera subsystem with both sensor MCLKs and internal processing clocks. Risks/study: large number of PLL variants and CPAS mirror clocks makes parentage review important.

## `sources/bpf-next/include/dt-bindings/clock/qcom,x1e80100-dispcc.h`
Purpose: X1E80100 display clock binding. Key symbols: MDSS, DPTX0-3, MDP, PCLK, RSCC, PLL, sleep/XO clocks plus resets and GDSCs; extra reset IDs cover DPTX USB-router link interfaces. Dependencies: none. Integration: close to SM8650 layout but with extra per-link areset controls. Risks/study: these added areset IDs are easy to miss when porting from phone SoCs.

## `sources/bpf-next/include/dt-bindings/clock/qcom,x1e80100-gcc.h`
Purpose: X1E80100 top-level GCC binding. Key symbols: very large clock space for AV1E, camera, display, GPU, many PCIe instances, QUP wrap0/1/2, UFS, USB2/USB3/USB4, video, extensive GDSCs, and resets. Dependencies: none. Integration: primary ABI for a much broader laptop/compute SoC than the SM86xx phone parts. Risks/study: repeated lane/port families and mux/source IDs make copy/paste mistakes likely.

## `sources/bpf-next/include/dt-bindings/clock/qcom,x1e80100-gpucc.h`
Purpose: X1E80100 GPU_CC binding. Key symbols: CB/CRC/CX/GMU/hub/memnoc/GFX3D/PLL clocks, CX/GX GDSCs, and nine resets. Dependencies: none. Integration: richer than SM8650, including explicit demet/xo divider and GFX3D clock paths. Risks/study: reset macro formatting is visibly inconsistent in spacing, a small signal of copy/edit churn.

## `sources/bpf-next/include/dt-bindings/clock/qcom,x1e80100-tcsr.h`
Purpose: X1E80100 TCSR reference-enable binding. Key symbols: clock-ref enables for multiple PCIe widths, USB3 MP lanes, USB2 lanes, UFS PHY, USB4, and eDP. Dependencies: none. Integration: sideband reference control for a platform with many external high-speed PHYs. Risks/study: names encode topology (`2L`, `8L`, `MP0`, etc.); board DTS must map those precisely.

## `sources/bpf-next/include/dt-bindings/clock/r7s72100-clock.h`
Purpose: older Renesas-style clock binding for R7S72100 using base clocks plus MSTP bank bit positions. Key symbols: `R7S72100_CLK_*` core clocks and grouped `MSTP2` through `MSTP13` module bits. Dependencies: none. Integration: consumers need both the macro and its MSTP bank context from comments. Risks/study: module values repeat across banks, so the bank comment is part of the ABI meaning.

## `sources/bpf-next/include/dt-bindings/clock/r7s9210-cpg-mssr.h`
Purpose: Renesas CPG/MSSR core-clock IDs for R7S9210. Key symbols: six core clocks `I/G/B/P1/P1C/P0`. Dependencies: includes `renesas-cpg-mssr.h`. Integration: used with generic selectors like `<&cpg CPG_CORE R7S9210_CLK_I>`. Risks/study: only core clocks are defined here; module clocks live elsewhere or are implicit in driver tables.

## `sources/bpf-next/include/dt-bindings/clock/r8a73a4-clock.h`
Purpose: older Renesas binding mixing CPG clock IDs with MSTP bank bit numbers for R8A73A4. Key symbols: core PLL/divider clocks and selected MSTP1-5 module bits. Dependencies: none. Integration: DT consumers refer to these IDs while clock driver interprets bank grouping from comments. Risks/study: sparse module coverage indicates this is not a complete SoC-wide enumeration.

## `sources/bpf-next/include/dt-bindings/clock/r8a7740-clock.h`
Purpose: Renesas R8A7740 clock binding in legacy CPG/MSTP style. Key symbols: 17 core clocks, selected MSTP1-4 bits, and `SUBCK` values. Dependencies: none. Integration: encodes both top-level sources and module gate bit positions. Risks/study: multiple naming domains in one header mean reviewers must distinguish true clock IDs from bank-local stop bits.

## `sources/bpf-next/include/dt-bindings/clock/r8a7742-cpg-mssr.h`
Purpose: core-clock ID list for R8A7742. Key symbols: `Z/Z2/ZG/.../OSC` plus SD/MMC/QSPI/CAN clocks. Dependencies: `renesas-cpg-mssr.h`. Integration: generic Renesas CPG/MSSR consumer header. Risks/study: no resets/module IDs; compare with close cousins to see which SD/MMC channels are present.

## `sources/bpf-next/include/dt-bindings/clock/r8a7743-cpg-mssr.h`
Purpose: core-clock IDs for R8A7743. Key symbols: similar Gen2 clock families with reduced storage/SD set versus other variants. Dependencies: `renesas-cpg-mssr.h`. Integration: stable numeric ABI for DT references. Risks/study: visible omissions like no `Z2` and fewer SD/MMC clocks are variant-significant.

## `sources/bpf-next/include/dt-bindings/clock/r8a7744-cpg-mssr.h`
Purpose: core-clock IDs for R8A7744. Key symbols: Gen2 `Z*`, bus, DDR, SD/MMC, QSPI, CAN, OSC clocks. Dependencies: `renesas-cpg-mssr.h`. Integration: another close R-Car variant header. Risks/study: numbers intentionally mirror only this SoC; cross-SoC reuse would be incorrect despite similar names.

## `sources/bpf-next/include/dt-bindings/clock/r8a7745-cpg-mssr.h`
Purpose: core-clock IDs for R8A7745. Key symbols: `Z2/ZG/.../CPEX/OSC` and storage-related clocks. Dependencies: `renesas-cpg-mssr.h`. Integration: DT-facing ABI for the CPG driver. Risks/study: presence of both `CP` and `CPEX` is a useful variant marker when comparing later headers.

## `sources/bpf-next/include/dt-bindings/clock/r8a77470-cpg-mssr.h`
Purpose: compact core-clock binding for R8A77470. Key symbols: `Z2`, several `S*` divisors, `SD0/1/2`, `QSPI`, `CPEX`, `RCAN`, `OSC`. Dependencies: `renesas-cpg-mssr.h`. Integration: reduced-feature SoC variant. Risks/study: smaller list means device support assumptions from bigger R-Car parts will not carry over.

## `sources/bpf-next/include/dt-bindings/clock/r8a774a1-cpg-mssr.h`
Purpose: core-clock IDs for R8A774A1 with many `S0/S1/S2/S3` divisors. Key symbols: broad divider families, `HDMI`, `CSI0`, `CANFD`, `RPC`, `MSO`. Dependencies: `renesas-cpg-mssr.h`. Integration: richer Gen3-style clock taxonomy for DT. Risks/study: divider proliferation is the main complexity; exact suffixes encode clock domain ratios.

## `sources/bpf-next/include/dt-bindings/clock/r8a774b1-cpg-mssr.h`
Purpose: core-clock binding for R8A774B1. Key symbols: similar divider-heavy family, with `DDR` but without some `CRD2`/`ZB3D4` style extras. Dependencies: `renesas-cpg-mssr.h`. Integration: DT ABI for a specific R-Car derivative. Risks/study: very close to `r8a774e1`; small deltas are likely the portability trap.

## `sources/bpf-next/include/dt-bindings/clock/r8a774c0-cpg-mssr.h`
Purpose: core-clock IDs for R8A774C0. Key symbols: extended divider families including `S0D24`, `ZA2/ZA8/Z2D`, `LV0/LV1`, `CSI0`, `CANFD`. Dependencies: `renesas-cpg-mssr.h`. Integration: more display/video-centric clock variants visible in the core list. Risks/study: this file is a good reference for later high-variant R-Car naming patterns.

## `sources/bpf-next/include/dt-bindings/clock/r8a774e1-cpg-mssr.h`
Purpose: core-clock binding for R8A774E1. Key symbols: wide divider set, `HDMI`, `CSI0`, `CANFD`, SD0-3, RPC, MSO. Dependencies: `renesas-cpg-mssr.h`. Integration: standard Renesas `<&cpg CPG_CORE ...>` consumer contract. Risks/study: close naming to `r8a774a1`/`b1` means variant drift should be reviewed line-by-line.

## `sources/bpf-next/include/dt-bindings/clock/r8a7778-clock.h`
Purpose: legacy Renesas binding for R8A7778 with CPG plus MSTP bank bits. Key symbols: core `PLLA/PLLB/B/OUT/P/S/S1` and module bits across MSTP0/1/3/5. Dependencies: none. Integration: driver must interpret bank-local stop bits using the comment groupings. Risks/study: header exports only selected modules, not an exhaustive table.

## `sources/bpf-next/include/dt-bindings/clock/r8a7779-clock.h`
Purpose: legacy R8A7779 CPG/MSTP binding. Key symbols: core PLL and divider clocks, MSTP0/1/3 module bits for serial, USB, DU, VIN, SDHI, MMC. Dependencies: none. Integration: DTS binds to banked stop-bit numbers through this header. Risks/study: module numbers are raw bit positions; the “MSTP n” comments are semantically required.

## `sources/bpf-next/include/dt-bindings/clock/r8a7790-cpg-mssr.h`
Purpose: core-clock binding for R8A7790. Key symbols: full Gen2/Gen3-style set including `ADSP`, `IMP`, `SSP`, SD/MMC, QSPI, `RCAN`, `OSC`. Dependencies: `renesas-cpg-mssr.h`. Integration: foundational R-Car Gen2 header for DTS clock specifiers. Risks/study: many later headers are derived variants of this family; differences are the important study surface.

## `sources/bpf-next/include/dt-bindings/clock/r8a7791-cpg-mssr.h`
Purpose: core-clock IDs for R8A7791. Key symbols: similar to `r8a7790` but with fewer SD/MMC/storage entries and no `IMP`. Dependencies: `renesas-cpg-mssr.h`. Integration: variant-specific ABI for the CPG driver. Risks/study: subtle omissions are what break blind header substitution.

## `sources/bpf-next/include/dt-bindings/clock/r8a7792-cpg-mssr.h`
Purpose: core-clock IDs for R8A7792. Key symbols: `IMP`, compact storage set, `CP/CPEX`, `RCAN`, `OSC`. Dependencies: `renesas-cpg-mssr.h`. Integration: used by DT to name only the clocks the SoC exposes. Risks/study: this file is notably smaller than sibling Gen2 parts; missing SD channel split is intentional.

## `sources/bpf-next/include/dt-bindings/clock/r8a7793-cpg-mssr.h`
Purpose: core-clock binding for R8A7793. Key symbols: `ADSP`, `SSP/SSPRS`, SD0/2/3, MMC0, QSPI, CAN, oscillator. Dependencies: `renesas-cpg-mssr.h`. Integration: same generic Renesas interface. Risks/study: nearly parallel to `r8a7791`; deltas are small enough to require careful audit.

## `sources/bpf-next/include/dt-bindings/clock/r8a7794-cpg-mssr.h`
Purpose: core-clock IDs for R8A7794. Key symbols: `Z2`, `CP`, `ADSP`, SD/MMC, `QSPI`, `CPEX`, `RCAN`, `OSC`. Dependencies: `renesas-cpg-mssr.h`. Integration: another SoC-specific index space consumed through generic CPG bindings. Risks/study: despite familiar names, numbering is unique per file and must not be mixed across SoCs.

## `sources/bpf-next/include/dt-bindings/clock/r8a7795-cpg-mssr.h`
Purpose: core-clock binding for R8A7795, including ES2.0 additions. Key symbols: broad divider families, `SSP1/2`, `RPC`, `HDMI`, `CSI0`, and extra ES2.0 `S0D2/3/6/8/12` IDs. Dependencies: `renesas-cpg-mssr.h`. Integration: one header serves multiple silicon revisions. Risks/study: appended ES2.0 IDs are ABI-visible revision extensions, not replacements.

## `sources/bpf-next/include/dt-bindings/clock/r8a7796-cpg-mssr.h`
Purpose: core-clock IDs for R8A7796. Key symbols: expanded divisor families, `ZB3D4`, SD0-3, `SSP1/2`, `RPC`, `HDMI`, `CSI0`, `CANFD`. Dependencies: `renesas-cpg-mssr.h`. Integration: standard R-Car Gen3 consumer header. Risks/study: comment notes removed `CLK_CSIREF`; such gaps matter when comparing historical docs.

## `sources/bpf-next/include/dt-bindings/clock/r8a77961-cpg-mssr.h`
Purpose: core-clock binding for R8A77961. Key symbols: essentially the `r8a7796` family set with its own SoC-prefixed namespace. Dependencies: `renesas-cpg-mssr.h`. Integration: DT ABI for a derivative variant. Risks/study: formatting alignment is uneven, but numeric ordering remains the real contract.

## `sources/bpf-next/include/dt-bindings/clock/r8a77965-cpg-mssr.h`
Purpose: core-clock IDs for R8A77965. Key symbols: broad divider set, SD0-3, `SSP1/2`, `RPC`, `HDMI`, `CSI0`, `CANFD`. Dependencies: `renesas-cpg-mssr.h`. Integration: variant-specific clock namespace for DTS. Risks/study: compared with `r8a77961`, some high-end extras are absent; that absence is the binding difference.

## `sources/bpf-next/include/dt-bindings/clock/r8a77970-cpg-mssr.h`
Purpose: core-clock binding for R8A77970. Key symbols: smaller set with `FRAY`, `CSI0`, `CANFD`, `RPC`, `MSO`, and limited SD support. Dependencies: `renesas-cpg-mssr.h`. Integration: reduced automotive-oriented derivative. Risks/study: uncommon clocks like `FRAY` highlight domain-specific peripherals.

## `sources/bpf-next/include/dt-bindings/clock/r8a77980-cpg-mssr.h`
Purpose: core-clock IDs for R8A77980. Key symbols: `S0D24`, `ZB3D4`, `RPC`, `MSO`, `CANFD`, `CSI0`, `CP/CPEX`. Dependencies: `renesas-cpg-mssr.h`. Integration: leaner member of later R-Car families. Risks/study: no resets/modules here, so downstream bindings must combine this with other driver knowledge.

## `sources/bpf-next/include/dt-bindings/clock/r8a77990-cpg-mssr.h`
Purpose: core-clock binding for R8A77990. Key symbols: `S0D6C`, `S3D*C`, `ZA2/ZA8/Z2D`, `LV0/LV1`, `SD0/1/3`, `RPC`, `CANFD`, `CSI0`. Dependencies: `renesas-cpg-mssr.h`. Integration: more multimedia-oriented core clock set. Risks/study: suffix-heavy divider names are easy to transpose.

## `sources/bpf-next/include/dt-bindings/clock/r8a77995-cpg-mssr.h`
Purpose: core-clock IDs for R8A77995. Key symbols: compact divider families, `RPC/RPCD2`, `ZA2/ZA8/Z2D`, `LV0/LV1`, `CANFD`, `CP/CPEX`. Dependencies: `renesas-cpg-mssr.h`. Integration: minimalist variant header. Risks/study: comments explicitly note removed `SSP` clocks, so gaps are intentional ABI history.

## `sources/bpf-next/include/dt-bindings/clock/r8a779a0-cpg-mssr.h`
Purpose: core-clock binding for R8A779A0. Key symbols: `Z0/Z1/ZR/ZX`, `ZB30/31` families, DSI/VIP/ADGH/CNNDSP/ICU/VCBUS/CBFUSA. Dependencies: `renesas-cpg-mssr.h`. Integration: newer R-Car/V4H-style richer compute/vision clock taxonomy. Risks/study: naming shifts from older `ZB3` conventions show architectural generation change.

## `sources/bpf-next/include/dt-bindings/clock/r8a779f0-cpg-mssr.h`
Purpose: core-clock IDs for R8A779F0. Key symbols: many domain-tagged divisors (`_MM`, `_RT`, `_PER`, `_HSC`, `_CC`), `SASYNC*`, `DBGSOC_HSC`, `RSW2`, `CBFUSA`. Dependencies: `renesas-cpg-mssr.h`. Integration: domain-specific clocking is encoded directly in the ABI names. Risks/study: this is one of the clearest examples of per-domain derived clock namespaces.

## `sources/bpf-next/include/dt-bindings/clock/r8a779g0-cpg-mssr.h`
Purpose: core-clock binding for R8A779G0. Key symbols: rich per-domain divisors for VIO/VC/MM/U3DG/RT/PER/HSC, `VIOBUS/VCBUS`, `DSIEXT/DSIREF`, `IMPA`, `CPEX`, `CBFUSA`, `CP`. Dependencies: `renesas-cpg-mssr.h`. Integration: high-end multimedia SoC clock ABI. Risks/study: long list is grouped semantically by domain; preserving that grouping helps review.

## `sources/bpf-next/include/dt-bindings/clock/r9a06g032-sysctrl.h`
Purpose: Renesas R9A06G032 sysctrl clock IDs rather than a classic CPG map. Key symbols: many named output/divider aliases, AHB/HCLK gates, UART/I2C/SPI/GMAC/NAND/USB clocks. Dependencies: none. Integration: consumers reference sysctrl-managed IDs directly. Risks/study: several macros intentionally alias the same numeric ID, so name semantics matter more than uniqueness.

## `sources/bpf-next/include/dt-bindings/clock/r9a07g043-cpg.h`
Purpose: R9A07G043 CPG binding with core clocks, module clocks, and resets in one file. Key symbols: core `CLK_*`, module IDs for CA55/DMAC/SDHI/USB/Ethernet/etc., and reset IDs. Dependencies: `renesas-cpg-mssr.h`. Integration: broader than old `cpg-mssr` core-only headers; DTS can describe full clock/reset topology here. Risks/study: comments mark RZ/G2UL-only and RZ/Five-only items, so SKU filtering is part of correct use.

## `sources/bpf-next/include/dt-bindings/clock/r9a07g044-cpg.h`
Purpose: R9A07G044 full CPG binding. Key symbols: core clocks, wide module-clock set including GPU/H264/CRU/MIPI/LCDC, and corresponding resets. Dependencies: `renesas-cpg-mssr.h`. Integration: single header for both clock and reset consumers on this SoC. Risks/study: richer than `r9a07g043`; module clock numbering is separate from core clock numbering.

## `sources/bpf-next/include/dt-bindings/clock/r9a07g054-cpg.h`
Purpose: R9A07G054 full CPG binding with DRP/STPAI additions. Key symbols: core clocks add `CLK_DRP_*`; module clocks add `STPAI_*`; resets add `STPAI_ARESETN`. Dependencies: `renesas-cpg-mssr.h`. Integration: AI/accelerator-related clocking is visible directly in the binding. Risks/study: compare with `r9a07g044` to isolate accelerator-specific ABI growth.

## `sources/bpf-next/include/dt-bindings/clock/r9a08g045-cpg.h`
Purpose: R9A08G045 full CPG binding. Key symbols: core clocks with `P0..P5`, `OC0/OC1`, many module clocks spanning OSTA/SSI/USB/Ethernet/CANFD/PDM/PCI/SPDIF/I3C/VBAT, plus reset lines. Dependencies: `renesas-cpg-mssr.h`. Integration: dense RZ-family SoC clock/reset ABI. Risks/study: module and reset spaces are large and parallel; device-level bring-up depends on matching both correctly.

## `sources/bpf-next/include/dt-bindings/clock/r9a09g011-cpg.h`
Purpose: very large R9A09G011 module-clock and reset binding. Key symbols: no core-clock section; instead many subsystem/module clocks across security, storage, PCI/USB, media, timers/PWM, ICB, CA53, DRPA, MMC, DDI, and matching resets. Dependencies: `renesas-cpg-mssr.h`. Integration: appears organized around subsystem blocks rather than traditional CPG core clocks. Risks/study: block-based numbering and naming are the main structure to preserve.

## `sources/bpf-next/include/dt-bindings/clock/raspberrypi,rp1-clocks.h`
Purpose: RP1 clock ID list for Raspberry Pi’s southbridge-style chip. Key symbols: PLL cores/outputs, system/peripheral clocks, GP clocks, video/DPI clocks, RP1B0-only extra outputs, and DSI byteclocks. Dependencies: none. Integration: drivers can request RP1-managed clocks by stable ID. Risks/study: header guard name is nonstandard and not `_H__`-suffixed; comments explicitly split DSI clocks as driver-managed.

## `sources/bpf-next/include/dt-bindings/clock/renesas,r8a779h0-cpg-mssr.h`
Purpose: core-clock IDs for R8A779H0. Key symbols: extensive per-domain divisors, `VIOBUS/VCBUS`, `IMPA/IMPB`, `RGMII`, `CPEX`, `CBFUSA`, `CP`. Dependencies: `renesas-cpg-mssr.h`. Integration: latest-generation Renesas core-clock ABI with strong domain naming. Risks/study: compare against `r8a779g0` for generation continuity and renamed buses.

## `sources/bpf-next/include/dt-bindings/clock/renesas,r9a08g045-vbattb.h`
Purpose: tiny binding for the R9A08G045 VBATT block clock selections. Key symbols: `VBATTB_XC`, `XBYP`, `MUX`, `VBATTCLK`. Dependencies: none. Integration: auxiliary always-on/battery-backed clock block, separate from the main CPG header. Risks/study: only four IDs, so naming is the whole semantic payload.

## `sources/bpf-next/include/dt-bindings/clock/renesas,r9a08g046-cpg.h`
Purpose: R9A08G046 full CPG binding with extensive core, module, and reset IDs. Key symbols: very broad `CLK_P*` and `CLK_M*` core families, CA55/XSPI/SDHI/GE3D/CRU/LVDS/USB/Ethernet/RSCI/RSPI/CANFD/VBAT/BSC module clocks, and corresponding resets. Dependencies: `renesas-cpg-mssr.h`. Integration: large next-generation Renesas SoC clock/reset ABI. Risks/study: this file introduces many interface-specific clocks (`*_IACLK*`, TX/RX phase clocks), so signal-path review is critical.

## `sources/bpf-next/include/dt-bindings/clock/renesas,r9a09g047-cpg.h`
Purpose: minimal R9A09G047 core-clock list. Key symbols: a short set for system, CA55 cores/peripheral clock, CM33, CST, IOTOP, SPI, GBETH, USB2/USB3 references. Dependencies: `renesas-cpg-mssr.h`. Integration: much narrower than the older RZ/R-Car headers, likely exposing only public top-level clocks. Risks/study: no module clocks or resets are defined here.

## `sources/bpf-next/include/dt-bindings/clock/renesas,r9a09g056-cpg.h`
Purpose: minimal R9A09G056 core-clock list. Key symbols: similar small set for CA55 cores/peripheral, CM33, CST, IOTOP, USB2, GBETH, SPI, USB3. Dependencies: `renesas-cpg-mssr.h`. Integration: compact clock namespace for a newer Renesas platform. Risks/study: naming differs slightly from `r9a09g047` (`CORE_CLK` vs `CORECLK`), which matters for code-generation or comparisons.

## `sources/bpf-next/include/dt-bindings/clock/renesas,r9a09g057-cpg.h`
Purpose: minimal R9A09G057 core-clock header. Key symbols: adds second USB2 core and second USB3 reference/core pair relative to smaller siblings. Dependencies: `renesas-cpg-mssr.h`. Integration: exposes only a concise public clock list. Risks/study: useful to compare against `r9a09g056` to see how extra USB instances are modeled.

## `sources/bpf-next/include/dt-bindings/clock/renesas,r9a09g077-cpg-mssr.h`
Purpose: compact R9A09G077 core-clock list. Key symbols: CA55 cluster clocks, CR52 CPUs, several PCLK domains, SDHI/USB, ETCLKA-E, XSPI clocks, and `PCLKCAN`. Dependencies: `renesas-cpg-mssr.h`. Integration: newer naming style oriented around CPU clusters and external-timer clocks. Risks/study: no module/reset IDs; focus is top-level clock exposure.

## `sources/bpf-next/include/dt-bindings/clock/renesas,r9a09g087-cpg-mssr.h`
Purpose: compact R9A09G087 core-clock header. Key symbols: same visible structure as `r9a09g077` with CA55/CR52/PCLK/SDHI/USB/ETCLK/XSPI/CAN clocks. Dependencies: `renesas-cpg-mssr.h`. Integration: parallel SoC variant. Risks/study: identical visible content means differentiation likely happens in driver data, not this header.

## `sources/bpf-next/include/dt-bindings/clock/renesas-cpg-mssr.h`
Purpose: generic selector constants for Renesas CPG/MSSR clock specifiers. Key symbols: `CPG_CORE` and `CPG_MOD`. Dependencies: none. Integration: almost every Renesas `*-cpg-mssr.h` or `*-cpg.h` relies on this to distinguish core-clock IDs from module-clock IDs in DT phandles. Risks/study: tiny but foundational ABI.

## `sources/bpf-next/include/dt-bindings/clock/rk3036-cru.h`
Purpose: Rockchip RK3036 CRU binding for clocks and soft resets. Key symbols: generic PLL/core IDs, `SCLK/ACLK/PCLK/HCLK` gate IDs, and `SRST_*` indices. Dependencies: none. Integration: DT and CRU driver share these raw indices. Risks/study: generic macro names like `PLL_APLL` collide across Rockchip headers, so only one SoC header should be included at a time.

## `sources/bpf-next/include/dt-bindings/clock/rk3066a-cru.h`
Purpose: RK3066A subtype overlay for reset IDs. Key symbols: additional `SRST_*` indices only. Dependencies: includes `rk3188-cru-common.h`. Integration: inherits shared clock IDs from RK3188 common definitions and overrides/extends reset mapping for RK3066A. Risks/study: this header is incomplete by design; consumers need the common include for the full namespace.

## `sources/bpf-next/include/dt-bindings/clock/rk3128-cru.h`
Purpose: RK3128 CRU clock and reset binding. Key symbols: PLL/core clocks, many `SCLK/DCLK/ACLK/PCLK/HCLK` IDs, and a large reset index set. Dependencies: none. Integration: complete SoC-wide ABI for CRU-managed resources. Risks/study: the same conceptual clock can appear as source, gate, drv, and sample variants; naming precision matters.

## `sources/bpf-next/include/dt-bindings/clock/rk3188-cru-common.h`
Purpose: shared Rockchip RK3188-family common clock/reset IDs. Key symbols: PLL/core clocks, gate IDs across all clock classes, and a broad reset table. Dependencies: none. Integration: base namespace reused by `rk3066a-cru.h` and `rk3188-cru.h`. Risks/study: subtype headers layer extra reset indices on top, so this should be read as a common baseline, not a full SoC description by itself.

## `sources/bpf-next/include/dt-bindings/clock/rk3188-cru.h`
Purpose: RK3188-specific overlay on the RK3188 common header. Key symbols: additional/reset-delta `SRST_*` definitions for extra cores, timers, HSIC, GPS, GPU bridge, and PTM/CTI blocks. Dependencies: includes `rk3188-cru-common.h`. Integration: final RK3188 binding is the common file plus these variant-specific reset indices. Risks/study: only reset deltas are added here.

## `sources/bpf-next/include/dt-bindings/clock/rk3228-cru.h`
Purpose: RK3228 CRU binding. Key symbols: PLL/core IDs, many peripheral/media clock gates, and a large reset map covering USB, video, crypto, and display subsystems. Dependencies: none. Integration: used directly by DT clock/reset consumers on RK3228. Risks/study: media blocks are split into pre/core/noC clocks, so review should track hierarchy rather than names alone.

## `sources/bpf-next/include/dt-bindings/clock/rk3288-cru.h`
Purpose: RK3288 CRU binding. Key symbols: five PLLs, extensive `SCLK/ACLK/PCLK/HCLK`, dual DDR controller references, and a very large reset namespace. Dependencies: none. Integration: full ABI for a feature-rich multimedia SoC. Risks/study: this file contains many parallel PHY/controller/reset groups; numbering density makes accidental reuse easy.

## `sources/bpf-next/include/dt-bindings/clock/rk3308-cru.h`
Purpose: RK3308 CRU binding with unusually audio-heavy clocking. Key symbols: many UART/I2C/PWM/timer clocks, NAND/SD/eMMC/SFC, MAC, PMU/DDR, multiple I2S/PDM/SPDIF routes and mux/src clocks, plus resets. Dependencies: none. Integration: DT can model both peripheral clocks and detailed audio clock topology. Risks/study: numerous `SRC`, `MUX`, `OUT`, TX/RX variants make this one of the more intricate Rockchip clock ABIs.

## `sources/bpf-next/include/dt-bindings/clock/rk3328-cru.h`
Purpose: RK3328 CRU binding. Key symbols: PLL/core clocks, storage/media/network/USB clocks, display dclks, multiple ACLK/PCLK/HCLK groups, and reset indices. Dependencies: none. Integration: standard Rockchip DT clock/reset ABI. Risks/study: USB3 and MAC2PHY/MAC2IO paths have many closely related IDs that should be checked as sets.

## `sources/bpf-next/include/dt-bindings/clock/rk3368-cru.h`
Purpose: RK3368 CRU binding. Key symbols: dual big/little PLL/ARM clocks, broad peripheral/media clock gates, and a long reset map covering cluster, memory, video, PHY, and peripheral logic. Dependencies: none. Integration: expresses both heterogenous CPU-cluster and multimedia clocking in one flat ID space. Risks/study: reset namespace shows duplicated subsystem patterns for big/little clusters and display/video blocks, so cluster affiliation is the key reading aid.
