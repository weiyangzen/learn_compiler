## `sources/bpf-next/include/dt-bindings/reset/mt7629-resets.h`
Purpose: MediaTek MT7629 reset ID map for multiple reset domains: `INFRACFG`, `PERICFG`, PCIe, SSUSB, and ETH. Important symbols are the domain-prefixed numeric IDs such as `MT7629_INFRA_*`, `MT7629_PERI_*`, `MT7629_PCIE*_*`, and `MT7629_ETHSYS_*`; numbering is sparse and domain-local rather than globally contiguous. Dependencies/integration: header-only DT binding constants consumed by MT7629 DTS reset specifiers and the matching reset-controller driver. Risks/study notes: do not mix IDs across domains; PCIe/USB/Ethernet resets use separate numbering spaces, and missing values imply hardware bit positions, not omissions to “fix.”

## `sources/bpf-next/include/dt-bindings/reset/mt7986-resets.h`
Purpose: Reset IDs for MT7986 split across `INFRACFG`, `TOPRGU`, and `ETHSYS`. Important symbols include explicit domain sizes via `*_SW_RST_NUM`, which act as count/upper-bound metadata alongside reset bit IDs. Dependencies/integration: consumed by MT7986 DTS and reset driver code selecting the correct register bank. Risks/study notes: IDs are sparse and domain-specific; the `*_SW_RST_NUM` values are part of ABI expectations and should not be confused with valid reset lines.

## `sources/bpf-next/include/dt-bindings/reset/mt8135-resets.h`
Purpose: Older MediaTek MT8135 reset map covering `INFRACFG` and `PERICFG`. Important symbols are peripheral-oriented `MT8135_PERI_*_SW_RST` plus a small `INFRA` set for memory/system blocks. Dependencies/integration: exported to DTS bindings for the MT8135 reset controller. Risks/study notes: numbering jumps from low bits to 32+ in `INFRA`, indicating separate register words/bitfields; consumers must use domain-aware specifiers.

## `sources/bpf-next/include/dt-bindings/reset/mt8173-resets.h`
Purpose: MT8173 reset IDs for `INFRACFG`, `MMSYS`, and `PERICFG`. Important symbols include the lone display reset `MT8173_MMSYS_SW0_RST_B_DISP_DSI0`, showing that some subsystems expose only a narrow reset surface here. Dependencies/integration: DT-facing constants shared between board DTS files and the MT8173 reset implementation. Risks/study notes: subsystem coverage is uneven; `RST_B` naming in MMSYS suggests active-low hardware semantics, so numeric IDs should not be interpreted without controller knowledge.

## `sources/bpf-next/include/dt-bindings/reset/mt8183-resets.h`
Purpose: Large MT8183 reset catalog spanning `INFRACFG_AO`, `MMSYS`, and `TOPRGU`. Important symbols include a dense `INFRACFG_AO` namespace up to `MT8183_INFRACFG_SW_RST_NUM 128` plus top-level multimedia/domain resets in `TOPRGU`. Dependencies/integration: used by DTS reset cells for always-on infra, display, and top reset-generator blocks. Risks/study notes: this file mixes several reset register words into one namespace; the large sparse ranges and `*_SW_RST_NUM` constants are part of binding ABI and should not be renumbered.

## `sources/bpf-next/include/dt-bindings/reset/mt8186-resets.h`
Purpose: MT8186 reset IDs for `TOPRGU`, one MMSYS reset, and a tiny `INFRA` subset. Important symbols are the `MT8186_TOPRGU_*` block and `MT8186_TOPRGU_SW_RST_NUM`, which define the main domain boundary. Dependencies/integration: shared DT ABI for MT8186 reset consumers. Risks/study notes: scope is intentionally partial; absence of more MMSYS/INFRA lines here means other bindings or drivers likely own them, so consumers should not extrapolate IDs.

## `sources/bpf-next/include/dt-bindings/reset/mt8188-resets.h`
Purpose: MT8188 reset IDs for `TOPRGU`, a small `INFRA` set, and large display/video domains `VDO0` and `VDO1`. Important symbols are the many `MT8188_VDO0_RST_*` and `MT8188_VDO1_RST_*` entries representing display pipeline block resets. Dependencies/integration: DT constants for several independent reset providers on MT8188. Risks/study notes: `VDO0`/`VDO1` numbering restarts at zero per provider; many names are pipeline-internal async/merge blocks, so incorrect domain selection is the main integration hazard.

## `sources/bpf-next/include/dt-bindings/reset/mt8192-resets.h`
Purpose: MT8192 reset IDs for `TOPRGU`, a single MMSYS reset, and a few `INFRA` lines. Important symbols include `MT8192_TOPRGU_SW_RST_NUM` plus specific infra thermal/PCIe-related resets. Dependencies/integration: consumed by DTS nodes that reference MT8192 top and infra reset controllers. Risks/study notes: `MT8192_TOPRGU_SW_RST_NUM` is `23` even though the highest named reset is `23`; consumers must know whether the controller treats this as count or max index.

## `sources/bpf-next/include/dt-bindings/reset/mt8195-resets.h`
Purpose: MT8195 reset IDs for `TOPRGU`, `INFRA`, and the large `VDOSYS1` display/video output subsystem. Important symbols are the many `MT8195_VDOSYS1_SW0/1_RST_B_*` constants spanning multiple software reset banks. Dependencies/integration: DT ABI for top reset generation and display pipeline block resets. Risks/study notes: `TOPRGU_SW_RST_NUM` is `16` despite named IDs up to `23`, so it likely means number of top-level resettable groups, not numeric ceiling; that mismatch is worth verifying in driver code during deeper study.

## `sources/bpf-next/include/dt-bindings/reset/nuvoton,ma35d1-reset.h`
Purpose: Flat reset enumeration for Nuvoton MA35D1. Important symbols run from `MA35D1_RESET_CHIP` through `MA35D1_RESET_SSPCC`, with `MA35D1_RESET_COUNT` giving total binding size. Dependencies/integration: used directly in DT reset cells for a single controller namespace. Risks/study notes: unlike many SoC files, this is one global space rather than per-bank domains; `RESET_COUNT` is ABI-significant and should stay aligned with the highest enumerated ID plus one.

## `sources/bpf-next/include/dt-bindings/reset/nuvoton,npcm7xx-reset.h`
Purpose: NPCM7xx reset bindings modeled around three register blocks: `IPSRST1`, `IPSRST2`, and `IPSRST3`. Important symbols include both register-offset selectors (`NPCM7XX_RESET_IPSRST*`) and per-register bit indices like `NPCM7XX_RESET_FIU3` or `NPCM7XX_RESET_PCIE_RC`. Dependencies/integration: DTS must pair the correct reset-module register with a bit index; the header does not flatten them into one namespace. Risks/study notes: reuse of small integers across modules is intentional, so callers must keep the bank context.

## `sources/bpf-next/include/dt-bindings/reset/nvidia,tegra114-car.h`
Purpose: Minimal Tegra114 CAR binding exposing one reset line. Important symbols are the helper macro `TEGRA114_RESET(x)` and `TEGRA114_RST_DFLL_DVCO`. Dependencies/integration: DT consumers use the computed CAR reset index expected by the Tegra CAR driver. Risks/study notes: the encoded index formula bakes register-bank layout into the ABI; changing it would break consumers even though only one exported reset exists here.

## `sources/bpf-next/include/dt-bindings/reset/nvidia,tegra264.h`
Purpose: Flat reset ID list for many Tegra264 engines and peripherals. Important symbols cover I2C/SPI/UART, Ethernet MAC/PCS/MACSEC, storage, camera/ISP, MPHY/UFS, and DSP/APE groups. Dependencies/integration: used as a single DT-facing reset namespace for the Tegra264 controller. Risks/study notes: no count macro is provided; numbering is contiguous enough for table-driven code, but additions must preserve existing IDs.

## `sources/bpf-next/include/dt-bindings/reset/pistachio-resets.h`
Purpose: Reset IDs for the Pistachio SoC controller. Important symbols enumerate peripheral resets plus `PISTACHIO_RESET_MAX`. Dependencies/integration: single namespace consumed by DTS and the Pistachio reset driver. Risks/study notes: `PISTACHIO_RESET_MAX` equals the highest ID, not an element count, so code must not assume `MAX + 1` semantics without checking the driver.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-apq8084.h`
Purpose: Qualcomm GCC reset bindings for APQ8084 with a flat list of block control resets (`*_BCR`) and restart lines. Important symbols span NOCs, BLSP serial engines, USB/PCIe/UFS/SATA, multimedia, and subsystem restart entries. Dependencies/integration: consumed by the GCC driver and DTS reset specifiers using one global GCC namespace. Risks/study notes: `*_BCR` and `*_RESTART` share one numeric space; callers must understand whether a reset is a local block reset or full subsystem restart.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-ipq5018.h`
Purpose: GCC reset/areset IDs for IPQ5018, covering classic block resets and many bus/interface async resets. Important symbols distinguish `*_BCR` from `*_ARES`, with detailed PCIe, UBI, WCSS, and UNIPHY paths. Dependencies/integration: single DT namespace for the IPQ5018 GCC provider. Risks/study notes: this file mixes hard resets and fabric/interface aresets; naming, not numbering, is the only clue, so study driver expectations before using a line for functional reset sequencing.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-ipq6018.h`
Purpose: GCC reset IDs for IPQ6018, with a dense mix of `*_BCR`, `*_ARES`, clamp enables, port resets, and subsystem-specific lines. Important symbols include NSS, PCIe, UBI, UNIPHY, LPASS, and WCSS reset families. Dependencies/integration: DT ABI for the IPQ6018 GCC reset controller. Risks/study notes: some entries are not literal resets (`*_CLAMP_ENABLE`), but they still occupy reset IDs in the binding; consumers must follow driver semantics rather than assume uniform hardware behavior.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-ipq806x.h`
Purpose: Legacy IPQ806x GCC reset namespace with many fabric, PCIe, USB, NSS, GMAC, and crypto resets. Important symbols are mostly raw reset names rather than `*_BCR`, reflecting older Qualcomm style. Dependencies/integration: one flat namespace exported to GCC DT consumers. Risks/study notes: similar names appear across PCIe ports and NSS channels; incorrect line selection is easy because the header encodes no grouping metadata beyond names.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-mdm9615.h`
Purpose: GCC reset IDs for MDM9615 modem-class SoC, including PCIE, GSBI, CE, SATA, USB, MSS, and RIVA domains. Important symbols show modem/subsystem orientation via `MSS_*`, `GSS_*`, and fabric resets. Dependencies/integration: used by GCC DT reset cells for MDM9615 targets. Risks/study notes: several names closely mirror MSM8960, so reuse across SoCs would be unsafe despite visual similarity.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8660.h`
Purpose: GCC reset bindings for MSM8660, covering bus fabrics, ADM, RPM, PMIC, USB, GSBI, modem, and security blocks. Important symbols include many fabric-local resets and separate CPU core/system reset lines. Dependencies/integration: one reset namespace for the MSM8660 GCC driver. Risks/study notes: the header is older and bus-heavy; many resets act on interconnect slices rather than peripherals, so integration requires controller-specific knowledge.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8916.h`
Purpose: GCC reset IDs for MSM8916. Important symbols are almost entirely `*_BCR` block resets for BLSP, MMSS, camera, graphics, SMMU, and bus timeout units. Dependencies/integration: DTS consumers reference these IDs against the MSM8916 GCC provider. Risks/study notes: compared with newer Qualcomm files this one is cleaner and mostly block resets, but there is still no domain split, so ABI stability depends on preserving exact numbering.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8939.h`
Purpose: MSM8939 GCC reset bindings, largely matching MSM8916 but with extra UART/camera/USB/CPP entries near the tail. Important symbols add `GCC_BLSP1_UART3_BCR`, `CAMSS_CSI2*`, `GCC_USB_FS_BCR`, and `GCC_CPP_TBU_BCR`. Dependencies/integration: same GCC-style single namespace for DTS. Risks/study notes: very close to MSM8916; the delta set matters, so cross-SoC header substitution would silently mis-map late IDs.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8960.h`
Purpose: GCC reset IDs for MSM8960, structurally very similar to MDM9615. Important symbols cover bus fabrics, GSBI, USB, SATA, CE, MSS, and PCIE reset paths. Dependencies/integration: exported as MSM8960 GCC DT ABI. Risks/study notes: there is a probable typo-looking symbol `SATA_RXOOB_RESE`, but as a published macro name it is ABI surface and should be preserved unless coordinated broadly.

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8974.h`
Purpose: GCC reset bindings for MSM8974/APQ8974-era platforms using mostly `*_BCR` and restart lines. Important symbols include BLSP1/2, NOC timeouts, USB, SDCC, MMSS, and subsystem restarts. Dependencies/integration: single GCC reset namespace for DT. Risks/study notes: this file is the base style later reused by APQ8084; keeping numeric compatibility matters more than local naming polish.

## `sources/bpf-next/include/dt-bindings/reset/qcom,ipq5210-gcc.h`
Purpose: GCC reset/areset IDs for IPQ5210 with QUPV3, PCIe, UNIPHY, USB, NSS, MDIO, and QRNG coverage. Important symbols again mix `*_BCR`, `*_ARES`, and plain `*_RESET` entries, especially for PCIe sticky/aux/AHB paths. Dependencies/integration: one GCC reset provider namespace. Risks/study notes: three naming classes imply different hardware actions; consumers should not treat all IDs as equivalent pulse resets.

## `sources/bpf-next/include/dt-bindings/reset/qcom,ipq5424-gcc.h`
Purpose: Very large IPQ5424 GCC reset namespace covering QUPV3, PCIe x4, USB, NSS/WCSS/Q6, DDRSS/GEMNOC, security, and debug fabrics. Important symbols span both block resets and aresets across multiple interconnect layers. Dependencies/integration: DT ABI for the IPQ5424 GCC controller, likely table-driven in driver code because of size. Risks/study notes: this file is semantically heterogeneous; areset vs block-reset confusion is the main study concern, especially around PCIe and subsystem debug paths.

## `sources/bpf-next/include/dt-bindings/reset/qcom,ipq5424-nsscc.h`
Purpose: IPQ5424 NSS clock/reset controller binding focused on PPE, NSSNOC, ports, UNIPHY lanes, and XGMAC PTP refs. Important symbols mix `*_BCR` and many `*_CLK_ARES` lane/clock-domain resets. Dependencies/integration: separate from GCC; DTS must target the NSSCC provider, not GCC. Risks/study notes: names refer heavily to clock/reset crossings; lane-specific RX/TX aresets are easy to misuse if port-to-UNIPHY topology is not understood.

## `sources/bpf-next/include/dt-bindings/reset/qcom,ipq9574-gcc.h`
Purpose: IPQ9574 GCC reset namespace with BLSP, PCIe x4, NSS, UNIPHY, USB, WCSS, crypto, and interconnect resets. Important symbols include both classical `*_BCR` and many per-path `*_ARES` or explicit `*_RESET` lines for UNIPHY/USB. Dependencies/integration: single GCC DT-facing reset ID space. Risks/study notes: multiple related IPQ families exist nearby; IDs and available blocks differ, so using the wrong family header would be a silent ABI bug.

## `sources/bpf-next/include/dt-bindings/reset/qcom,ipq9574-nsscc.h`
Purpose: IPQ9574 NSSCC reset/areset IDs for EDMA, CE, crypto, PPE, HAQ, UBI cores, per-port MAC/RX/TX, UNIPHY lanes, and partial/full resets. Important symbols include clamp-enable-like UBI controls and many duplicated pattern families per port/core. Dependencies/integration: bound to the NSSCC reset provider, not GCC. Risks/study notes: several macros are infrastructure controls rather than simple device resets; the six-port pattern makes off-by-one port mistakes plausible.

## `sources/bpf-next/include/dt-bindings/reset/qcom,mmcc-apq8084.h`
Purpose: Multimedia clock controller reset IDs for APQ8084. Important symbols target Venus/VPU/MDSS/camera/graphics and MMSS fabric resets. Dependencies/integration: separate MMCC provider from GCC; DT reset cells must reference the multimedia reset controller. Risks/study notes: many camera resets appear as per-subblock lines; grouping by pipeline stage is useful when tracing camera bring-up.

## `sources/bpf-next/include/dt-bindings/reset/qcom,mmcc-msm8960.h`
Purpose: MMCC reset IDs for MSM8960 multimedia blocks. Important symbols span AXI/AHB interface resets plus functional resets for VPE, IJPEG, VFE, HDMI, CSI, VCAP, and SMMU slices. Dependencies/integration: DT ABI for the MSM8960 MMCC provider. Risks/study notes: interface resets and core resets coexist for the same engine, so driver sequencing often matters more than the raw ID list.

## `sources/bpf-next/include/dt-bindings/reset/qcom,mmcc-msm8974.h`
Purpose: MMCC reset bindings for MSM8974. Important symbols cover SPDM, Venus, MDSS, camera subblocks, OXILI GPU, and MMSS NOC resets. Dependencies/integration: separate from GCC and used by MMCC reset consumers in DT. Risks/study notes: similar to APQ8084 but not identical; platform variants may share most names while differing in numbering and available blocks.

## `sources/bpf-next/include/dt-bindings/reset/qcom,qca8k-nsscc.h`
Purpose: NSSCC reset/areset binding for QCA8K switch/NSS integration. Important symbols model switch core, APB bridge, MAC0-5 datapaths, SerDes channels, GEPHY system resets, and global/XPCS resets. Dependencies/integration: DT consumers of the QCA8K NSSCC provider use this as a flat namespace. Risks/study notes: the dense per-MAC RX/TX/SRDS naming is topology-sensitive; study port-to-serdes mapping before using any line operationally.

## `sources/bpf-next/include/dt-bindings/reset/qcom,sar2130p-gpucc.h`
Purpose: Minimal GPUCC reset IDs for SAR2130P. Important symbols are `GPUCC_GPU_CC_GX_BCR`, `GPUCC_GPU_CC_ACD_BCR`, and `GPUCC_GPU_CC_GX_ACD_IROOT_BCR`. Dependencies/integration: used by the Qualcomm GPU clock/reset controller binding. Risks/study notes: tiny surface area implies most GPU sequencing is elsewhere; this file only names exposed resettable blocks.

## `sources/bpf-next/include/dt-bindings/reset/qcom,sdm845-aoss.h`
Purpose: AOSS restart IDs for SDM845 subsystem restarts. Important symbols are subsystem-level restart lines like `AOSS_CC_MSS_RESTART`, `AOSS_CC_GPU_RESTART`, and `AOSS_CC_DISPSS_RESTART`. Dependencies/integration: separate provider from GCC/PDC; DTS reset consumers target the AOSS reset controller. Risks/study notes: these are coarse restart controls, not peripheral resets.

## `sources/bpf-next/include/dt-bindings/reset/qcom,sdm845-pdc.h`
Purpose: PDC reset synchronizer IDs for SDM845. Important symbols are `*_SYNC_RESET` lines for apps, modem, GPU, display, WLAN, and other domains. Dependencies/integration: bound to the PDC reset controller rather than GCC/AOSS. Risks/study notes: semantic emphasis is synchronization/reset bridging between domains, so behavior is likely different from ordinary block reset pulsing.

## `sources/bpf-next/include/dt-bindings/reset/qcom,sm8350-videocc.h`
Purpose: VideoCC reset IDs for SM8350 CVP/MVS video engines. Important symbols split interface, MVS0/MVS1, and companion clock/reset paths. Dependencies/integration: small dedicated provider for video reset lines. Risks/study notes: `*_CLK_ARES` indicates clock-side areset, not just engine hard reset, which matters for sequencing.

## `sources/bpf-next/include/dt-bindings/reset/qcom,sm8450-gpucc.h`
Purpose: GPUCC reset bindings for SM8450. Important symbols cover ACD, CX, fast hub, FF, GFX3D AON, GMU, GX, XO, and GX ACD iroot. Dependencies/integration: used by the SM8450 GPU reset controller. Risks/study notes: CX/GX/AON distinctions map to different GPU power/clock domains; using the wrong line could reset only infrastructure or only the graphics core.

## `sources/bpf-next/include/dt-bindings/reset/qcom,sm8650-gpucc.h`
Purpose: GPUCC reset bindings for SM8650, effectively the same exposed surface as SM8450. Important symbols mirror the SM8450 GPU domain breakdown. Dependencies/integration: DT ABI for the SM8650 GPUCC provider. Risks/study notes: identical naming does not guarantee identical underlying register layout; binding stability relies on the provider implementation, not on header similarity alone.

## `sources/bpf-next/include/dt-bindings/reset/qcom,x1e80100-gpucc.h`
Purpose: GPUCC reset IDs for X1E80100. Important symbols are similar to recent Qualcomm GPUCC headers but add `GPUCC_GPU_CC_CB_BCR`. Dependencies/integration: consumed by the X1E80100 GPUCC reset provider in DT. Risks/study notes: near-match with SM8450/SM8650 can mislead reviewers; the extra `CB` block is the obvious compatibility delta.

## `sources/bpf-next/include/dt-bindings/reset/raspberrypi,firmware-reset.h`
Purpose: Tiny firmware-mediated reset binding for Raspberry Pi. Important symbols are `RASPBERRYPI_FIRMWARE_RESET_ID_USB` and `RASPBERRYPI_FIRMWARE_RESET_NUM_IDS`. Dependencies/integration: DT users call into a firmware-backed reset provider rather than an MMIO controller. Risks/study notes: only one exported reset exists; `NUM_IDS` is count metadata, not another reset line.

## `sources/bpf-next/include/dt-bindings/reset/realtek,rtd1195.h`
Purpose: RTD1195 reset bindings split across several hardware banks: soft reset 1/2/3 and ISO reset. Important symbols are bank-local bit indices such as `RTD1195_RSTN_*` and `RTD1195_ISO_RSTN_*`. Dependencies/integration: DTS and driver must preserve bank context; the numeric IDs are not globally unique across all banks. Risks/study notes: reset polarity is encoded in the `RSTN` naming convention, suggesting active-low semantics.

## `sources/bpf-next/include/dt-bindings/reset/realtek,rtd1295.h`
Purpose: RTD1295 reset bindings for multiple soft-reset banks plus ISO reset. Important symbols cover SATA, PCIe, USB, video, display, and peripheral blocks, with many closely related PCIe/SATA PHY lines. Dependencies/integration: consumed with bank-aware controller logic, not as one flat namespace. Risks/study notes: repeated small integers across banks are intentional; PHY/power/stitch/core distinctions are easy to confuse.

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3506-cru.h`
Purpose: RK3506 CRU reset ID table flattened from many `SOFTRST_CONxx` registers. Important symbols are `SRST_*` entries grouped by comment blocks that annotate the source reset register. Dependencies/integration: DT consumers use these IDs with the RK3506 CRU reset provider; the comments preserve register provenance for driver tables and manual tracing. Risks/study notes: flattened numbering hides hardware register boundaries, so the `SOFTRST_CON` comments are important study aids when correlating with manuals.

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3528-cru.h`
Purpose: Large RK3528 CRU reset map covering CPU, buses, DDR, multimedia, PCIe, USB, audio, and display blocks. Important symbols are the dense `SRST_*` enumeration and consistent subsystem naming for BIU/core/peripheral slices. Dependencies/integration: one DT-facing reset namespace for the RK3528 CRU. Risks/study notes: many logical blocks have several associated resets; “PO”, “P”, “H”, “A”, “M”, and core variants should be treated as separate clock/reset domains, not aliases.

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3562-cru.h`
Purpose: RK3562 reset binding flattened from several clock/reset units (`CRU`, `PMU0`, `PMU1`, DDR, sub-DDR, PERI). Important symbols are grouped with comments naming source reset registers and offsets, plus a notably out-of-sequence `SRST_P_DDR_PHY 290`. Dependencies/integration: used by the RK3562 reset driver to expose one namespace across multiple internal reset blocks. Risks/study notes: the non-monotonic placement of `290` inside the DDR section stands out and may mirror a fixed ABI decision; do not renumber for local neatness.

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3576-cru.h`
Purpose: Very large RK3576 reset table spanning nearly the full SoC: audio, buses, DDR, NPU, storage, PCIe/SATA/UFS/USB, multimedia, display, GPU, PMU. Important symbols use Rockchip’s standard `SRST_*` naming with extensive domain granularity. Dependencies/integration: DT ABI for a broad CRU reset provider; likely consumed by many drivers directly. Risks/study notes: same engine often has BIU, peripheral, core, timer, and PHY resets; review exact path ownership before picking one for driver recovery logic.

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3588-cru.h`
Purpose: Massive RK3588 reset binding covering top, audio, buses, DDR channels, RKNN/NPU, storage, PCIe, SATA, multimedia, display, GPU, security, PMU, and SCMI-secure subsets. Important symbols include both normal `SRST_*` and secure `SCMI_SRST_*` namespaces, plus many per-channel DDR and pipeline resets. Dependencies/integration: one of the most complex reset ABIs here; DTS may reference CRU or SCMI-secure reset domains depending on ownership. Risks/study notes: secure and non-secure reset namespaces overlap conceptually but not numerically; mixing providers is a real hazard.

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rv1126b-cru.h`
Purpose: RV1126B reset ID list flattened from several CRUs (`TOPCRU`, `BUSCRU`, `PERICRU`, `CORECRU`, `PMUCRU`, `PMU1CRU`, `DDRCRU`, `SUBDDRCRU`, `VICRU`, `VEPUCRU`, `NPUCRU`, `VDOCRU`, `VCPCRU`). Important symbols follow Rockchip `SRST_*` patterns and preserve reset-bank provenance in comments. Dependencies/integration: DT constants for a multi-provider-internals, single-binding-visible reset space. Risks/study notes: this file is new and wide; comments naming source CRU/registers are essential because the numeric enumeration alone loses structural locality.

## `sources/bpf-next/include/dt-bindings/reset/sama7g5-reset.h`
Purpose: Very small SAMA7G5 reset binding exposing three USB PHY resets. Important symbols are `SAMA7G5_RESET_USB_PHY1..3`. Dependencies/integration: DT consumers of the SAMA7G5 reset controller use a tiny fixed namespace. Risks/study notes: IDs start at `4`, implying lower values are reserved or defined elsewhere in hardware; consumers must not assume zero-based continuity.

## `sources/bpf-next/include/dt-bindings/reset/snps,hsdk-reset.h`
Purpose: Synopsys HSDK reset controller indices for a handful of top-level peripherals. Important symbols are simple flat IDs like `HSDK_APB_RESET`, `HSDK_USB_RESET`, and `HSDK_EBI_RESET`. Dependencies/integration: single namespace for a small reset provider. Risks/study notes: minimal abstraction and no count macro; easy to use, but any future extension must preserve existing numbering.

## `sources/bpf-next/include/dt-bindings/reset/sophgo,sg2042-reset.h`
Purpose: Flat reset IDs for Sophgo SG2042 spanning CPUs, DMA, efuse, timers, GPIO, storage, UART/SPI, PCIe, DDR, FAU, and a large `RXU` block array. Important symbols include contiguous `RST_RXU0` through `RST_RXU31`. Dependencies/integration: one global reset namespace exposed to DTS. Risks/study notes: repeated functional families are contiguous and table-friendly; additions should preserve these ranges because software may derive array sizes implicitly.

## `sources/bpf-next/include/dt-bindings/reset/spacemit,k3-resets.h`
Purpose: SpacemiT K3 reset bindings split by controller domains: `MPMU`, `APBC`, `APMU`, and `DCIU`. Important symbols use per-domain local numbering and cover both peripheral and CPU-cluster resets. Dependencies/integration: consumers must target the correct reset provider/bank; these are not a single flat namespace. Risks/study notes: identical small integers recur between domains by design, and APBC/APMU split usually tracks always-on peripheral vs application subsystem ownership.

## `sources/bpf-next/include/dt-bindings/reset/st,stm32mp21-rcc.h`
Purpose: STM32MP21 RCC reset IDs for many peripherals plus a small SCMI reset subset. Important symbols are peripheral `_R` entries and separate `RST_SCMI_*` IDs for secure/remote-managed resets. Dependencies/integration: DT may reference the RCC provider or SCMI provider depending on reset ownership. Risks/study notes: unlike older STM32MP1 headers, IDs are dense and zero-based; the SCMI namespace is independent and should not be mixed with RCC numeric values.

## `sources/bpf-next/include/dt-bindings/reset/st,stm32mp25-rcc.h`
Purpose: STM32MP25 RCC reset binding with a dense zero-based peripheral list and an SCMI subset. Important symbols include `STM32MP25_LAST_RESET` as an explicit size marker and the `RST_SCMI_*` companion IDs. Dependencies/integration: used by both native RCC and SCMI-managed reset consumers. Risks/study notes: `LAST_RESET` is likely count-like metadata for driver bounds; keeping it aligned with the published list matters.

## `sources/bpf-next/include/dt-bindings/reset/starfive,jh7110-crg.h`
Purpose: StarFive JH7110 reset IDs split by provider: `SYSCRG`, `AONCRG`, `STGCRG`, `ISPCRG`, and `VOUTCRG`. Important symbols include per-provider `*_END` constants and detailed sub-block naming for buses, codecs, PCIe, USB, and media pipelines. Dependencies/integration: DTS must choose the right reset provider node; the numeric values are provider-local. Risks/study notes: `*_END` is provider size metadata, and the multi-controller split is the main structural fact to retain.

## `sources/bpf-next/include/dt-bindings/reset/starfive-jh7100.h`
Purpose: StarFive JH7100 reset binding for a single large namespace covering CPU, DMA/NOC, media, DDR, DSP, USB, NN, VIN/VOUT, and low-speed peripherals. Important symbols use `RST` vs `RSTN` naming to reflect polarity/semantics. Dependencies/integration: consumed by the JH7100 reset provider with `JH7100_RSTN_END` as size marker. Risks/study notes: active-low-looking `RSTN` names dominate; any conversion to generic names in code review would risk ABI churn.

## `sources/bpf-next/include/dt-bindings/reset/stericsson,db8500-prcc-reset.h`
Purpose: DB8500 PRCC reset binding modeling several PRCC blocks and per-block reset bits. Important symbols include block selectors `DB8500_PRCC_1/2/3/6` and local reset indices inside each block. Dependencies/integration: callers need both PRCC block number and bit index, not just the local reset ID. Risks/study notes: there is one obvious naming inconsistency: `DB8500_PRCC_1_RESET_PER_MSP2` appears under PRCC 2 comments, so consumers must follow actual macro names, not comment placement alone.

## `sources/bpf-next/include/dt-bindings/reset/stih407-resets.h`
Purpose: STiH407 binding covering both powerdown requests and reset lines, plus separate Picophy resets. Important symbols split `*_POWERDOWN`, `*_SOFTRESET`, and `PICOPHY*_RESET`. Dependencies/integration: a single header feeds multiple controller semantics: power gating, soft reset, and PHY reset. Risks/study notes: identical low integers recur across those semantic groups, so provider context is mandatory.

## `sources/bpf-next/include/dt-bindings/reset/stm32mp1-resets.h`
Purpose: STM32MP1 reset binding using hardware-encoded numeric IDs instead of dense zero-based enumeration, plus an SCMI subset. Important symbols are the large literal values like `MCU_HOLD_BOOT_R 2144` or `TIM2_R 19456`, which likely encode bus/register position. Dependencies/integration: DTS and reset driver rely on these exact encoded IDs; SCMI IDs are a separate compact namespace. Risks/study notes: these numbers are not arbitrary orderings and should not be compacted.

## `sources/bpf-next/include/dt-bindings/reset/stm32mp13-resets.h`
Purpose: STM32MP13 reset IDs following the same hardware-encoded style as STM32MP1, with a tiny SCMI subset. Important symbols are the large literal reset values and `RST_SCMI_LTDC`/`RST_SCMI_MDMA`. Dependencies/integration: consumed by the RCC reset provider and optionally SCMI. Risks/study notes: encoded-value style means holes and ordering carry meaning; treat them as register-derived constants, not enum positions.

## `sources/bpf-next/include/dt-bindings/reset/sun20i-d1-ccu.h`
Purpose: Allwinner D1 CCU reset IDs for MBUS and many bus/peripheral domains. Important symbols follow the common Allwinner `RST_BUS_*` plus PHY-specific lines. Dependencies/integration: one CCU reset namespace used by DTS and CCU driver. Risks/study notes: this is a flat bus-reset model, so most IDs represent bus clock/reset gates rather than leaf-device-only resets.

## `sources/bpf-next/include/dt-bindings/reset/sun20i-d1-r-ccu.h`
Purpose: Allwinner D1 R-CCU reset bindings for always-on/RTC-side peripherals. Important symbols are the small `RST_BUS_R_*` set. Dependencies/integration: separate provider from the main CCU, typically used for R-domain peripherals. Risks/study notes: same peripheral category can exist in both main and R domains across Allwinner SoCs; provider selection matters.

## `sources/bpf-next/include/dt-bindings/reset/sun4i-a10-ccu.h`
Purpose: Early Allwinner A10 reset bindings, limited mostly to USB PHY and display/media engines. Important symbols are simple `RST_*` entries without bus-prefix granularity. Dependencies/integration: flat CCU reset namespace for legacy A10 platforms. Risks/study notes: unlike later Allwinner headers, this one is not bus-centric; comparisons across generations need care.

## `sources/bpf-next/include/dt-bindings/reset/sun50i-a100-ccu.h`
Purpose: Allwinner A100 CCU reset map for buses, media, storage, audio, USB, and display. Important symbols follow the later Allwinner pattern of `RST_MBUS`, `RST_BUS_*`, and PHY resets. Dependencies/integration: standard flat CCU reset namespace for A100. Risks/study notes: multiple DPSS tops and CSI/ISP split hint at newer display/camera partitioning relative to older sunxi parts.

## `sources/bpf-next/include/dt-bindings/reset/sun50i-a100-r-ccu.h`
Purpose: A100 R-CCU reset IDs for timer, PWM, PPU, UART/I2C, IR, and RTC domain blocks. Important symbols are `RST_R_*` entries. Dependencies/integration: separate always-on reset provider from the main CCU. Risks/study notes: small size and R-domain naming make this mostly straightforward; study alongside the main CCU when tracing suspend/resume issues.

## `sources/bpf-next/include/dt-bindings/reset/sun50i-a64-ccu.h`
Purpose: Allwinner A64 reset bindings for USB, DRAM/MBUS, and bus-level resets across media, storage, display, and serial peripherals. Important symbols use the common `RST_BUS_*` style plus `RST_DRAM` and `RST_MBUS`. Dependencies/integration: flat CCU reset namespace used by A64 DTS. Risks/study notes: the header combines PHY resets, global memory resets, and bus resets in one numbering space.

## `sources/bpf-next/include/dt-bindings/reset/sun50i-h6-ccu.h`
Purpose: Allwinner H6 CCU reset IDs for a broad set of buses including EMCE/VP9, IOMMU, USB, PCIe, HDMI, and audio hub. Important symbols show the evolution to more media/security blocks and explicit `RST_PCIE_POWERUP`. Dependencies/integration: used by the H6 CCU reset provider. Risks/study notes: `POWERUP` entries are not ordinary peripheral resets and may have different sequencing requirements.

## `sources/bpf-next/include/dt-bindings/reset/sun50i-h6-r-ccu.h`
Purpose: H6 R-CCU reset binding for timer/TWD/PWM/UART/I2C/IR/W1/RSB. Important symbols are the compact `RST_R_APB*_*` lines. Dependencies/integration: R-domain reset provider separate from main CCU. Risks/study notes: consistent with other Allwinner R-CCU headers; low complexity but easy to confuse with the main CCU due to similar peripheral names.

## `sources/bpf-next/include/dt-bindings/reset/sun50i-h616-ccu.h`
Purpose: Allwinner H616 CCU reset bindings for buses, media, storage, networking, USB, HDMI/TV, and LVDS. Important symbols include dual EMAC and multi-port USB PHY/EHCI/OHCI coverage. Dependencies/integration: standard flat H616 CCU reset namespace. Risks/study notes: the TV/display path has many adjacent resets; board bring-up often needs careful mapping between HDMI, TVE, and TCON blocks.

## `sources/bpf-next/include/dt-bindings/reset/sun55i-a523-ccu.h`
Purpose: Allwinner A523 main CCU reset bindings for buses, media, networking, USB/PCIe, and display. Important symbols include distinct display top domains, multiple MIPI DSI/TCON/LVDS instances, and a combined `RST_BUS_PCIE_USB3`. Dependencies/integration: flat reset namespace for the A523 main CCU. Risks/study notes: several generic-sounding names like `RST_BUS_3` are opaque without the manual, so deeper work should cross-check hardware documentation.

## `sources/bpf-next/include/dt-bindings/reset/sun55i-a523-mcu-ccu.h`
Purpose: A523 MCU-CCU reset IDs for DSP, NPU, MCU audio, timers, DMA, and RISC-V-related blocks. Important symbols isolate the MCU-side coprocessor/reset domain from the main CCU. Dependencies/integration: separate provider for MCU subsystem resets. Risks/study notes: many lines are internal fabric/core resets rather than external peripherals, so this header is mainly relevant to firmware/coproc integration.

## `sources/bpf-next/include/dt-bindings/reset/sun55i-a523-r-ccu.h`
Purpose: A523 R-CCU reset IDs for always-on timer, TWD, PWM, SPI, spinlock, mailbox, UART/I2C, PPU, IR, RTC, and CPUCFG. Important symbols are the `RST_BUS_R_*` entries. Dependencies/integration: distinct R-domain provider. Risks/study notes: similar layout to other modern Allwinner R-CCUs, which makes cross-family review easier but still not numerically interchangeable.

## `sources/bpf-next/include/dt-bindings/reset/sun5i-ccu.h`
Purpose: Very small Allwinner sun5i reset header for USB PHY, GPS, display engine, TVE, CSI, VE, GPU, and IEP. Important symbols are simple leaf reset IDs without bus qualifiers. Dependencies/integration: legacy flat CCU reset namespace. Risks/study notes: older naming style differs materially from later `RST_BUS_*` conventions, so generic code should not assume bus-reset semantics.

## `sources/bpf-next/include/dt-bindings/reset/sun6i-a31-ccu.h`
Purpose: Allwinner A31 reset bindings covering USB PHYs, AHB1/APB1/APB2 bus resets, and multimedia/peripheral blocks. Important symbols show the transition to bus-qualified names like `RST_AHB1_*` and `RST_APB2_*`. Dependencies/integration: CCU reset namespace for A31. Risks/study notes: several subsystems have multiple functional slices (`BE`, `FE`, `DEU`, `DRC`), so media reset sequencing may need multiple IDs.

## `sources/bpf-next/include/dt-bindings/reset/sun8i-a23-a33-ccu.h`
Purpose: Allwinner A23/A33 reset IDs for USB, MBUS, bus resets, media, codec, I2S, I2C, and UART. Important symbols are flat bus-level `RST_BUS_*` entries. Dependencies/integration: shared reset ABI for A23 and A33 families. Risks/study notes: shared-family headers simplify reuse but also constrain future ABI changes across both SoCs.

## `sources/bpf-next/include/dt-bindings/reset/sun8i-a83t-ccu.h`
Purpose: Allwinner A83T CCU reset bindings with USB, DRAM/MBUS, bus-level storage/media/network/display/audio, and serial resets. Important symbols include separate `RST_BUS_HDMI0`/`HDMI1` and multiple I2S/TDM lines. Dependencies/integration: flat CCU namespace used by A83T DTS. Risks/study notes: this file remains bus-reset centric; most resets are for bus access rather than isolated IP core state.

## `sources/bpf-next/include/dt-bindings/reset/sun8i-de2.h`
Purpose: Dedicated display engine 2 reset IDs for mixer, writeback, and rotator blocks. Important symbols are just `RST_MIXER0`, `RST_MIXER1`, `RST_WB`, and `RST_ROT`. Dependencies/integration: separate provider from the main CCU, likely under the DE2 block. Risks/study notes: this narrow scope is useful when tracing display pipeline ownership because these resets do not live in the main CCU namespace.

## `sources/bpf-next/include/dt-bindings/reset/sun8i-h3-ccu.h`
Purpose: Allwinner H3 CCU reset map for PHYs, MBUS, many bus peripherals, display/media, audio, and serial blocks. Important symbols include the note that `RST_BUS_SCR1` is “new resets imported in H5,” showing cross-family sharing. Dependencies/integration: flat CCU reset namespace for H3/H5-related support. Risks/study notes: compatibility reuse across H3 and H5 should be verified per consumer because the tail extension changes available IDs.

## `sources/bpf-next/include/dt-bindings/reset/sun8i-r-ccu.h`
Purpose: Generic sun8i R-CCU reset IDs for APB0 peripherals like IR, timer, RSB, UART, and I2C. Important symbols are a tiny set of `RST_APB0_*` constants, with comment-noted reservation of ID 4 on A31. Dependencies/integration: always-on/R-domain reset provider. Risks/study notes: the reserved slot documents ABI/hardware history and should not be repurposed casually.

## `sources/bpf-next/include/dt-bindings/reset/sun8i-r40-ccu.h`
Purpose: Allwinner R40 CCU reset bindings for USB PHYs, DRAM/MBUS, large media/display set, networking, audio, CAN, PS2, I2C, and UARTs. Important symbols cover both bus and global memory resets in one namespace. Dependencies/integration: flat CCU reset provider for R40. Risks/study notes: this is one of the denser sunxi headers; TVD/TVE/TCON groups are especially easy to misread without subsystem context.
