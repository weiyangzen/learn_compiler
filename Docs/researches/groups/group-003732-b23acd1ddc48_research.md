## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8550-rpmh.h`
Purpose: DT binding IDs for SM8550 RPMh interconnect nodes. Important symbols are zero-based `MASTER_*`/`SLAVE_*` enums grouped by fabric segment (`A1NOC`, `A2NOC`, `QUP_CORE`, `CNOC`, `GEM_NOC`, `LPASS`, `LLCC`, `MNOC`, `PCIE_ANOC`, `SNOC`); numbering restarts per segment, so IDs are local to the provider/driver table, not globally unique. No includes; consumed by Qualcomm interconnect DTs/drivers. Risks/study notes: many near-duplicate names and DISP/CAM_IFE variants make copy/paste errors easy, and these values are binding ABI.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8650-rpmh.h`
Purpose: SM8650 successor binding for RPMh interconnect node IDs. It follows the same segmented local-enum pattern as SM8550 but adds/changes nodes like `MASTER_QUP_3`, `MASTER_UBWC_P`, `MASTER_APSS_NOC`, `SLAVE_SERVICE_CNOC_CFG`, and simplified LLCC/MNOC topology. Integration is the same Qualcomm ICC DT path. Risks/study notes: same symbol families exist across SoCs but are not portable, and service/config nodes are easy to mismatch because numbering is segment-local.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8750-rpmh.h`
Purpose: RPMh interconnect IDs for SM8750. Notable deltas are `MASTER_SOCCP_AGGR_NOC`/`SLAVE_SOCCP`, `SLAVE_EVA_CFG`, `MASTER_VIDEO_EVA`, `MASTER_VIDEO_MVP`, `SLAVE_UBWC_P`, and a reduced PCIe topology versus older parts. No dependencies beyond DT inclusion. Risks/study notes: the header is still pure numeric ABI, and feature churn across adjacent SoCs means similar names can imply different topology.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,x1e80100-rpmh.h`
Purpose: RPMh interconnect IDs for the X1E80100 platform, with broader client-PC style topology. Important groups include DDR perf mode, multiple PCIe north/south fabrics, USB aggregate fabrics, LPASS paths, and many PCIe/USB endpoints. No includes; used by Qualcomm/X1E DTs plus ICC drivers. Risks/study notes: this file has the densest topology split in the set, so local numbering, north/south fabric distinctions, and USB aggregate vs endpoint nodes are the main review points.

## `sources/bpf-next/include/dt-bindings/interrupt-controller/amlogic,meson-g12a-gpio-intc.h`
Purpose: maps Meson G12A GPIO interrupt-controller IRQ IDs to GPIO bank pins. Important symbols are contiguous `IRQID_*` constants with comments documenting bank-to-range mapping (`GPIOAO`, `GPIOZ`, `GPIOH`, `BOOT`, `GPIOC`, `GPIOA`, `GPIOX`, `GPIOE`). No includes; consumed by GPIO interrupt DT nodes/drivers. Risks/study notes: bank widths are non-uniform, so the comments are part of the effective ABI documentation and off-by-one mistakes are easy.

## `sources/bpf-next/include/dt-bindings/interrupt-controller/apple-aic.h`
Purpose: small Apple AIC binding header. It includes [`irq.h`](#) semantics via `<dt-bindings/interrupt-controller/irq.h>`, defines interrupt class selectors `AIC_IRQ`/`AIC_FIQ`, and per-CPU local source IDs for hypervisor/guest timers and PMU events. Integration role is DT interrupt specifiers for Apple AIC-based systems. Risks/study notes: only the AIC-specific cells are defined here; trigger flags still come from `irq.h`.

## `sources/bpf-next/include/dt-bindings/interrupt-controller/arm-gic.h`
Purpose: canonical ARM GIC DT constants. Important symbols are cell-0 interrupt types (`GIC_SPI`, `GIC_PPI`, `GIC_ESPI`, `GIC_EPPI`) and cell-2 CPU mask helpers `GIC_CPU_MASK_RAW()`/`GIC_CPU_MASK_SIMPLE()`, with trigger flags imported from `<dt-bindings/interrupt-controller/irq.h>`. Integration is universal for GIC DT bindings. Risks/study notes: the mask helpers encode bits starting at bit 8, so callers must combine them with low-bit trigger flags rather than treat cell 2 as a single flat enum.

## `sources/bpf-next/include/dt-bindings/interrupt-controller/aspeed-scu-ic.h`
Purpose: interrupt cause IDs for Aspeed SCU interrupt controllers across AST2500/2600/2700 families. The file groups causes by SoC and controller instance (`IC0`..`IC3`), covering reset edges, PCIe PERST/RCRST, VGA changes, LPC reset, and MSI issue. No includes; used by SCU-IC DT nodes/drivers. Risks/study notes: numeric positions are intentionally instance-specific and reused across families, so mixing AST generations or controller instances will silently misroute events.

## `sources/bpf-next/include/dt-bindings/interrupt-controller/irq-st.h`
Purpose: STMicro syscfg interrupt-routing constants. Important symbols are source selectors like `ST_IRQ_SYSCFG_EXT_*`, `CTI_*`, `PMU_*`, `pl310_L2`, plus `ST_IRQ_SYSCFG_DISABLED` and inversion bitmasks `ST_IRQ_SYSCFG_EXT_*_INV`. No dependencies. Risks/study notes: `DISABLED` is an all-ones sentinel, not a normal IRQ ID, and the inversion flags are separate bitmasks rather than alternate source numbers.

## `sources/bpf-next/include/dt-bindings/interrupt-controller/irq.h`
Purpose: shared IRQ trigger-type ABI for DT bindings. It defines `IRQ_TYPE_NONE`, edge/level variants, and `IRQ_TYPE_EDGE_BOTH` as the OR of rising and falling. This file is the base dependency for multiple interrupt-controller headers. Risks/study notes: consumers rely on the bitmask structure here, so changing or reinterpreting these values would break broad binding compatibility.

## `sources/bpf-next/include/dt-bindings/interrupt-controller/irqc-rzg2l.h`
Purpose: Renesas RZ/G2L IRQC binding constants. It maps `RZG2L_NMI` to SPI0 and `RZG2L_IRQ0`..`RZG2L_IRQ7` to SPI1..SPI8. No includes. Risks/study notes: the constants are mapped-SPI indices, so treating them as raw IRQ input numbers without the documented offset will be wrong.

## `sources/bpf-next/include/dt-bindings/interrupt-controller/mips-gic.h`
Purpose: MIPS GIC DT constants for shared vs local interrupt classes. It includes `<dt-bindings/interrupt-controller/irq.h>` for trigger semantics and adds `GIC_SHARED`/`GIC_LOCAL`. Integration is the MIPS interrupt specifier first-cell namespace. Risks/study notes: the `GIC_*` prefix overlaps conceptually with ARM GIC, but these meanings are different.

## `sources/bpf-next/include/dt-bindings/interrupt-controller/mvebu-icu.h`
Purpose: Marvell EBU ICU group selectors. Important symbols are `ICU_GRP_NSR`, `ICU_GRP_SR`, `ICU_GRP_SEI`, and `ICU_GRP_REI`, used as interrupt specifier group values. No includes. Risks/study notes: values are sparse hex selectors, not ordinal priorities.

## `sources/bpf-next/include/dt-bindings/leds/common.h`
Purpose: shared LED DT binding vocabulary. It defines trigger type/boost enums, standardized color IDs (`LED_COLOR_ID_*`, with `LED_COLOR_ID_MAX` as a sentinel), and standardized function strings like `"power"`, `"status"`, `"kbd_backlight"`, `"wlan-5ghz"`. No includes; this is a cross-driver ABI surface for DT naming. Risks/study notes: the string macros are effectively stable ABI, and `LED_COLOR_ID_MAX` is a bound marker rather than a real color.

## `sources/bpf-next/include/dt-bindings/leds/leds-lp55xx.h`
Purpose: LP55xx charge-pump mode constants. It defines `LP55XX_CP_OFF`, `BYPASS`, `BOOST`, and `AUTO` for DT configuration of the LED driver. No dependencies. Risks/study notes: small header, but these numeric modes map directly onto driver behavior and should not be repurposed.

## `sources/bpf-next/include/dt-bindings/leds/leds-netxbig.h`
Purpose: Netxbig LED mode constants. Symbols encode off/on and hardware-driven SATA/timer behaviors (`NETXBIG_LED_*`). No includes. Risks/study notes: these are mode selectors, not generic boolean LED states.

## `sources/bpf-next/include/dt-bindings/leds/leds-ns2.h`
Purpose: simple NS2 LED mode constants. It provides `NS_V2_LED_OFF`, `ON`, and `SATA`. No dependencies. Risks/study notes: tiny ABI header; the SATA value is a special hardware-managed mode, not a color/function.

## `sources/bpf-next/include/dt-bindings/leds/leds-pca9532.h`
Purpose: PCA9532 binding enums for per-output role selection. It defines `PCA9532_TYPE_NONE`, `LED`, `N2100_BEEP`, `GPIO`, and `PCA9532_LED_TIMER2`. No includes. Risks/study notes: `N2100_BEEP` is a board-specific special case baked into the ABI.

## `sources/bpf-next/include/dt-bindings/leds/leds-pca955x.h`
Purpose: PCA955x output role selection. It defines `NONE`, `LED`, and `GPIO` types for DT configuration. No dependencies. Risks/study notes: straightforward, but shares naming patterns with PCA9532 while not exposing the same mode set.

## `sources/bpf-next/include/dt-bindings/leds/rt4831-backlight.h`
Purpose: Richtek RT4831 backlight binding constants. Important symbols are over-voltage levels `RT4831_BLOVPLVL_*` and channel-enable bitmasks `RT4831_BLED_CH*EN` with `RT4831_BLED_ALLCHEN`. No includes. Risks/study notes: the channel macros are meant to be ORed, and `ALLCHEN` assumes exactly four backlight channels.

## `sources/bpf-next/include/dt-bindings/mailbox/mediatek,mt8188-gce.h`
Purpose: full MT8188 GCE/CMDQ binding catalog. It defines thread priorities, subsystem IDs, a very large event-ID namespace spanning image/camera/display/video/vdec/venc blocks, plus sync tokens/resources for command-queue synchronization. No dependencies in this file. Risks/study notes: this is pure binding ABI with many sparse/reserved ranges, events and sync tokens are separate namespaces even when numbers are close, and manual maintenance burden is high because misnumbering silently breaks firmware-driver handshakes.

## `sources/bpf-next/include/dt-bindings/mailbox/qcom-ipcc.h`
Purpose: Qualcomm IPCC binding IDs. Important symbols are MPROC signal IDs (`GLINK_QMP`, `TZ`, `SMP2P`, `PING`) and client IDs (`AOP`, `TZ`, `MPSS`, `LPASS`, `APSS`, `GPU`, `PCIE*`, `GPDSP*`, etc.). No includes. Risks/study notes: client numbering has intentional holes, so tables must not assume dense IDs.

## `sources/bpf-next/include/dt-bindings/mailbox/tegra186-hsp.h`
Purpose: Tegra HSP mailbox binding helpers. It defines mailbox type selectors, a `SM_128BIT` feature flag, doorbell master bits, shared-mailbox direction flags, and `TEGRA_HSP_SM_RX/TX()` packing helpers. No includes. Risks/study notes: the RX/TX flag lives in bit 31 and the mailbox index is masked to 24 bits, so callers must treat these as packed fields, not plain indices.

## `sources/bpf-next/include/dt-bindings/media/omap3-isp.h`
Purpose: OMAP3 ISP PHY type constants. It distinguishes `OMAP3ISP_PHY_TYPE_COMPLEX_IO` from `OMAP3ISP_PHY_TYPE_CSIPHY`. No dependencies. Risks/study notes: minimal ABI header, but these values gate which PHY block the media driver expects.

## `sources/bpf-next/include/dt-bindings/media/tda1997x.h`
Purpose: TDA1997x media binding constants for video-port routing and audio interface configuration. It contains register-slot indices for 36-bit and 24-bit video ports, pin-group composition flags, and audio DAI format/layout/clock enums. Risks/study notes: the 24-bit slot numbers are intentionally sparse, and the visible swapped-pin macros use `TDA1997X_VP_SWAP` while the header defines `TDA1997X_VP_SWP`, which is either an external dependency or a typo worth checking.

## `sources/bpf-next/include/dt-bindings/media/tvp5150.h`
Purpose: TVP5150 input/output selectors. It defines composite/S-Video input IDs and normal vs black-screen output mode IDs. No includes. Risks/study notes: tiny header, but the output constants represent hardware mux behavior, not generic video states.

## `sources/bpf-next/include/dt-bindings/media/video-interfaces.h`
Purpose: shared media-endpoint bus/interface constants. Important symbols are `MEDIA_BUS_TYPE_*`, CSI-2 C-PHY line-order permutations, and pixel-clock sample edge modes. No includes. Risks/study notes: line-order enums only make sense for C-PHY, while clock-edge enums are shared across multiple bus types.

## `sources/bpf-next/include/dt-bindings/media/xilinx-vip.h`
Purpose: Xilinx AXI4-Stream Video IP format codes. It defines `XVIP_VF_*` values for YUV/RGB/RGBA/mono/custom formats. No includes. Risks/study notes: `XVIP_VF_RBG` is spelled exactly as in the binding source, so consumers should preserve the ABI spelling rather than “correct” it locally.

## `sources/bpf-next/include/dt-bindings/memory/mediatek,mt6893-memory-port.h`
Purpose: MT6893 larb/port to IOMMU-ID mapping plus comments documenting suggested 16 GB DMA region partitioning. It depends on `<dt-bindings/memory/mtk-memory-port.h>` but uses `MTK_M4U_DOM_ID(...)`, which is not defined in the visible shared header subset. Risks/study notes: null larbs and CCU carve-outs are explicitly documented, and the visible dependency mismatch suggests this file relies on an external macro/version not present in the provided subset.

## `sources/bpf-next/include/dt-bindings/memory/mediatek,mt8188-memory-port.h`
Purpose: MT8188 IOMMU binding map with software-reindexed larb IDs, per-port `MTK_M4U_ID(...)` encodings, DMA-region guidance, and comments splitting larbs across `iommu-vdo` vs `iommu-vpp`. It depends on [`mtk-memory-port.h`](#). Risks/study notes: hardware larb numbering differs from the exported software IDs, so comments like `larb19(21)` are important review anchors.

## `sources/bpf-next/include/dt-bindings/memory/mediatek,mt8189-memory-port.h`
Purpose: MT8189 IOMMU port map with standard larbs plus fake larbs for GCE, secure heaps, WFD, and APU. It includes [`mtk-memory-port.h`](#) and mostly uses `MTK_M4U_ID(...)`, but the visible `MTK_IFAIOMMU_PERI_ID(0, 26)` call does not match the one-argument helper in the shared header. Risks/study notes: fake larb namespaces are intentional ABI here, and the helper-signature mismatch is a visible integration risk in this subset.

## `sources/bpf-next/include/dt-bindings/memory/mediatek,mt8365-larb-port.h`
Purpose: compact MT8365 M4U port map. It uses `MTK_M4U_ID(...)` for four larbs covering display/MDP, VENC/JPEG, camera/WPE/FD, and VDEC. Dependency is [`mtk-memory-port.h`](#). Risks/study notes: generic macro names like `M4U_PORT_DISP_OVL0` are SoC-local and will collide conceptually with other MediaTek headers if mixed.

## `sources/bpf-next/include/dt-bindings/memory/mt2701-larb-port.h`
Purpose: MT2701 generation-1 M4U port numbering. Unlike later SoCs, it encodes flat port numbers using larb offsets (`LARB*_PORT_OFFSET`, `MT2701_M4U_ID_LARB*`) rather than the later `(larb<<5)|port` scheme. No shared include dependency is used. Risks/study notes: this generation difference is the key thing to remember; do not apply `MTK_M4U_ID` assumptions here.

## `sources/bpf-next/include/dt-bindings/memory/mt2712-larb-port.h`
Purpose: MT2712 M4U port map across ten larbs. It uses `MTK_M4U_ID(...)` and covers display, VDEC, camera, VENC, JPEG, MDP, and TV/video blocks. Dependency is [`mtk-memory-port.h`](#). Risks/study notes: the header is straightforward but still SoC-specific despite using very generic symbol names.

## `sources/bpf-next/include/dt-bindings/memory/mt6795-larb-port.h`
Purpose: MT6795 M4U mapping for display/MDP, VDEC, camera, VENC/JPEG/REMDC, and MJC. It depends on [`mtk-memory-port.h`](#). Risks/study notes: older block names like `REMDC_*` and `MJC_*` make this header visibly generation-specific despite the common macro style.

## `sources/bpf-next/include/dt-bindings/memory/mt8167-larb-port.h`
Purpose: MT8167 M4U port map over three larbs. It mixes camera and VENC traffic on larb1 and places VDEC on larb2, all encoded with `MTK_M4U_ID(...)`. Dependency is [`mtk-memory-port.h`](#). Risks/study notes: the mixed-function larb1 layout is less regular than newer SoCs and easy to misread.

## `sources/bpf-next/include/dt-bindings/memory/mt8173-larb-port.h`
Purpose: MT8173 M4U map spanning display, VDEC, camera, VENC/JPEG, a second display larb, and a CCU section. It includes [`mtk-memory-port.h`](#). Risks/study notes: the visible CCU definitions use `M4U_LARB7_ID`, but the file only defines larb IDs up to `M4U_LARB5_ID`; that unresolved macro is a concrete issue in the provided text.

## `sources/bpf-next/include/dt-bindings/memory/mt8183-larb-port.h`
Purpose: MT8183 M4U binding map, including display, VDEC, two VPU larbs, VENC, image pipeline/WPE/DPE/MFB/RSC/OWE, and raw camera blocks. It depends on [`mtk-memory-port.h`](#). Risks/study notes: the VPU and camera blocks add many semantically similar names, so keeping larb ownership straight matters more than the raw numbering.

## `sources/bpf-next/include/dt-bindings/memory/mt8186-memory-port.h`
Purpose: MT8186 IOMMU port map plus comments documenting 16 GB DMA-region partitioning and CCU carve-outs. It uses direct `MTK_M4U_ID(larb, port)` encodings without separate larb-ID macros. Dependency is [`mtk-memory-port.h`](#). Risks/study notes: several larbs are partial/sparse in this file, and the region comments are documentation only, not enforced by the macros.

## `sources/bpf-next/include/dt-bindings/memory/mt8192-larb-port.h`
Purpose: MT8192 M4U port definitions with documented DMA region policy, null larbs, and many repeated IMG/CAM block layouts. It uses `MTK_M4U_ID(...)` from [`mtk-memory-port.h`](#). Risks/study notes: repeated block shapes across larbs are convenient for pattern-matching but also raise copy/paste risk, especially around reserve/fake nodes and CCU ports.

## `sources/bpf-next/include/dt-bindings/memory/mt8195-memory-port.h`
Purpose: large MT8195 IOMMU binding map with explicit comments for 16 GB DMA partitioning and split ownership between two IOMMU HWs (`iommu-vdo` vs `iommu-vpp`). It uses `MTK_M4U_ID(...)` and infra IDs via `MTK_IFAIOMMU_PERI_ID(...)`. Risks/study notes: this file is topology-heavy; larb-to-IOMMU ownership and later infra ports are the main integration details to verify.

## `sources/bpf-next/include/dt-bindings/memory/mtk-memory-port.h`
Purpose: shared MediaTek memory-port encoding helpers. It defines `MTK_LARB_NR_MAX`, `MTK_M4U_ID(larb, port)`, reverse extractors `MTK_M4U_TO_LARB/PORT`, and `MTK_IFAIOMMU_PERI_ID(port)` as a peri/infra alias. Integration role is the base dependency for most MediaTek larb-port headers. Risks/study notes: the encoding hardcodes a 5-bit port field and 32-larb maximum, so SoC headers must fit that shape.

## `sources/bpf-next/include/dt-bindings/memory/nvidia,tegra264.h`
Purpose: Tegra264 memory/SMMU binding constants. Important symbols are pre-shifted stream IDs via `TEGRA264_SID(x)` and a separate memory-client ID namespace for MC/SMMU users like PCIE, VI, VIC, UFS, HDA, MGBE, GPU, and APE. No includes. Risks/study notes: unlike older Tegra headers, SIDs are encoded as `(x << 8)`, so mixing raw byte SIDs from other generations would be a concrete bug.

## `sources/bpf-next/include/dt-bindings/memory/tegra114-mc.h`
Purpose: Tegra114 memory-controller binding constants. It defines SWGROUP IDs and MC reset IDs for firewall/reset configuration. No includes. Risks/study notes: `TEGRA_SWGROUP_*` names recur in later Tegra headers with different enumerations, so these values are generation-specific.

## `sources/bpf-next/include/dt-bindings/memory/tegra124-mc.h`
Purpose: Tegra124 MC binding header with three namespaces: SWGROUP IDs, reset IDs, and detailed MC client IDs. It is used for memory-controller, SMMU/firewall, and reset integration. Risks/study notes: client IDs are sparse and generation-specific, and the shared `TEGRA_SWGROUP_*` names should not be assumed compatible with other Tegra families.

## `sources/bpf-next/include/dt-bindings/memory/tegra186-mc.h`
Purpose: Tegra186 MC/SMMU binding constants. It defines special/pass-through SIDs, many engine SIDs, host1x virtualization/context/VM SIDs, SE VM SIDs, and a large memory-client ID table. No includes. Risks/study notes: SID and memory-client namespaces are separate, virtualization-specific IDs are prominent here, and raw SID values differ in shape from newer Tegra264’s shifted encoding.

## `sources/bpf-next/include/dt-bindings/memory/tegra194-mc.h`
Purpose: Tegra194 extension of the Tegra186 model, with more SIDs for RCE/VI/ISP falcons, NVDLA, PVA, extra PCIe roots, NVDEC/NVENC instances, and a much larger client-ID table. Integration is the same MC/SMMU/firewall space. Risks/study notes: the header is a superset, not a drop-in alias; similar names can point to different availability/semantics across Tegra186 vs Tegra194.

## `sources/bpf-next/include/dt-bindings/memory/tegra20-mc.h`
Purpose: early Tegra20 memory-controller reset IDs and MC client IDs. It has no SWGROUP or SID layer, just raw reset/client enums for display, EPP, G2, MPE, VDE, VI, and related paths. No includes. Risks/study notes: this is an older binding style, so later Tegra mental models do not map cleanly onto it.

## `sources/bpf-next/include/dt-bindings/memory/tegra210-mc.h`
Purpose: Tegra210 MC header combining SWGROUP IDs, reset IDs, and MC client IDs, with later blocks like NVDEC, APE, NVJPG, SE, AXIAP, ETR, and TSECB added. No includes. Risks/study notes: it reuses common Tegra macro families but with Tegra210-specific enum contents, so cross-generation substitution is unsafe.
