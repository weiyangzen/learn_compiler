## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8998.h`
- DeviceTree ABI header for MSM8998 GCC; exports numeric IDs for BLSP1/2 QUP/UART, GP/GPLL sources, PCIe, UFS, USB3, GPU/MMSS/HMSS/MSS clocks plus GCC reset lines and GDSCs. Consumers are DT `clocks`, `resets`, and `power-domains` properties interpreted by the matching GCC driver.
- Notable details: very large mixed namespace, legacy-style raw numbering, and a non-obvious include guard (`...COBALT_H`) that aliases the SoC codename. Main risk is accidental renumbering or mixing clock/reset/GDSC namespaces when extending the table; study by subsystem blocks rather than the flat numeric sequence.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-qcm2290.h`
- GCC binding for QCM2290 with strong camera/media coverage: CAMSS, OPE/TFE/MCLK/CSI timers, QUPV3 wrapper 0, SDCC1/2, USB3 primary, Venus/Vcodec, and associated resets/GDSCs.
- Integration-wise this is the stable lookup table between DT nodes and the GCC driver. Risk centers on similarly named camera clocks (`*_CLK` vs `*_CLK_SRC`) and multiple resource classes in one file; group study around camera, QUPV3, storage, and USB/video domains.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-qcs404.h`
- QCS404 GCC ABI header covering BLSP1/2 serial blocks, EMAC, MDSS/display, Oxili GPU, PCIe, USB2/3, SDCC, crypto/CDSP-related clocks, resets, and two GDSCs.
- Important symbols are split across peripheral, display, Ethernet, and PCIe/USB islands. Risks are legacy flat numbering and adjacent source/branch clock names that are easy to confuse during DT authoring.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc7180.h`
- SC7180 GCC binding for QUPV3 wrap0/1, QSPI, SDCC1/2, UFS PHY, USB3 primary, NPU, video, PDM, and a small reset/GDSC set. It provides the DT-facing IDs the GCC driver resolves.
- The file is cleaner than older parts but still mixes source clocks, leaf clocks, resets, and power domains. Study notes: separate the always-on PLL/root entries from the bus/peripheral branches, and watch the UFS/USB auxiliary versus core clock families.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc7280.h`
- GCC IDs for SC7280, notably dual PCIe, dual QUPV3 wrappers with eight serial engines each, UFS PHY, dual USB3, SDCC1/2/4, camera/display/video buses, and power/reset resources.
- It is a pure ABI map for DT and the SC7280 GCC driver. Main risks are the repeated PCIe lane-specific symbols and the large number of wrapper engine clocks, which make copy/paste DT mistakes likely.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc8180x.h`
- Large flagship-class GCC binding for SC8180X: four PCIe controllers, multiple USB3 controllers, UFS card/UFS PHY/UFS card 2, three QUPV3 wrappers, EMAC, NPU, TSIF, SDCC, and extensive resets/GDSCs.
- Dependencies are purely structural: DT and the matching clock controller must agree on every index. Risks are high due to similarly repeated PCIe/UFS groups and the coexistence of “HW_CTL” clocks with ordinary branch clocks.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc8280xp.h`
- SC8280XP/Direwolf GCC ABI header with very broad coverage: multiple PCIe complexes, USB3 MP/prim/sec plus USB4 blocks, UFS card and PHY, triple QUPV3 wrappers, dual EMACs, display/video/camera fabrics, resets, and GDSCs.
- The include guard uses the codename (`...DIREWOLF_H`), which is easy to miss during refactors. This file is especially ABI-sensitive because it mixes many similar pipe/aux/refclk entries and numerous hardware-controlled UFS clocks.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdm660.h`
- Legacy SDM660 GCC binding for BLSP1/2, UFS, USB2/3, QSPI, SDCC1/2, GPU/MMSS/MSS fabric clocks, plus a small GDSC/reset set.
- It serves the usual DT-to-driver numeric contract. Study notes: older Qualcomm naming uses fewer comments and flatter grouping, so separate “source” macros from leaf clocks before tracing a path; risks are highest around UFS HW_CTL variants and similarly named USB master/mock UTMI clocks.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdm845.h`
- SDM845 GCC clock index header covering PCIe0/1, UFS card and PHY, USB3 primary/secondary, QUPV3 wrap0/1, TSIF, SDCC1/2/4, voltage-sensor controls, and resets/GDSCs.
- Important for DT because later-added symbols extend the table rather than reshaping it. Risks come from mixed-generation content in one file, especially appended SDCC1/VS control entries after the main block.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdx55.h`
- SDX55 modem/platform GCC binding with BLSP1 serial blocks, CE1 crypto, EMAC, PCIe, SDCC1, USB3, and power/reset indices.
- The numbering starts at `3`, implying reserved or externally defined earlier IDs; consumers must not assume zero-based density. This file is smaller, but the ABI risk is still real because modem trees often reference only a subset and silent reuse of IDs would be hard to notice.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdx65.h`
- Updated SDX65 GCC header with BLSP1, PCIe, SDCC1, PDM, SPMI fetcher, USB3, and corresponding resets plus two power domains.
- Compared with SDX55 it adds sleep/clkref/postdiv style controls and uses continuous numbering from zero. Risks are mostly around PCIe pipe/aux/rchg distinctions and the separate reset namespace.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm6115.h`
- SM6115 GCC binding centered on CAMSS/TFE/OPE/video/USB3/UFS/QUPV3 and basic system/display/GPU buses, with resets and GDSCs.
- The file shows a mixed evolution style: a main block, numeric gaps, and an appended set of additional camera/system definitions. Study it as two logical layers, and treat the gaps as ABI reservations rather than mistakes.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm6125.h`
- Large SM6125 GCC ABI header with extensive camera pipeline clocks (CCI/CPP/CSI/CSIPHY/JPEG/VFE), QUPV3 wrap0/1, SDCC, UFS PHY, USB3, display/GPU/video, and minimal resets.
- This is heavily camera-oriented, so dependencies are strongest with DT nodes for CAMSS sub-blocks. Risk comes from many near-duplicate CSI/IFE/VFE symbols and multiple independent power-domain namespaces in the same SoC family.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm6350.h`
- SM6350 GCC table for PCIe0, UFS PHY, USB3 primary, NPU, QUPV3 wrap0/1, SDCC1/2, display/video/GPU, and a compact reset/GDSC set.
- Notable entries are the UFS hardware-controlled clocks and distinct GPU/NPU main-div sources. DT authors need to distinguish PLL roots, source clocks, and leaf branches carefully; wrong IDs would silently select a valid but incorrect clock.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8150.h`
- SM8150 flagship GCC binding with EMAC, NPU, PCIe0/1, UFS card/UFS PHY plus HW_CTL variants, USB3 primary/secondary, QUPV3 wrap0/1/2, TSIF, and resets/GDSCs.
- It is an ABI-heavy “kitchen sink” header. Study notes: split by transport/storage/media subsystems, and pay special attention to paired card-vs-phy UFS resources and duplicated PCIe controller patterns.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8250.h`
- SM8250 GCC header for three PCIe controllers, UFS card/UFS PHY, USB3 primary/secondary, NPU, QUPV3 wrap0/1/2, SDCC2/4, TSIF, and related resets/power domains.
- Notable symbols include several `*_CLKREF_EN` gates and repeated PCIe instance templates. Risk is mostly human error from the repetitive index blocks, especially when copying DT snippets across controller instances.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8350.h`
- SM8350 GCC binding separates a small “HW clocks” section from the main GCC clock IDs; then adds PCIe0/1, UFS card/PHY, USB3 primary/secondary, QUPV3 wrap0/1/2, and resets/GDSCs.
- The dual-layer model is the main study point: hardware-observed pipe/symbol clocks sit alongside logical GCC branch clocks. Consumers must preserve both numbering and namespace intent; mixing them would break driver expectations.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8450.h`
- SM8450 GCC ABI file with HW clocks plus branch clocks for PCIe0/1, UFS PHY, USB3 primary, QUPV3 wrap0/1/2, SDCC2/4, display/video, and resets/GDSCs.
- It also appends SM8475-specific clock IDs, showing ABI reuse across close derivatives. Main risks are assuming the file is SM8450-only and overlooking the mixed root/source/leaf/hw-clock categories.

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-dispcc.h`
- Display clock-controller binding for Glymur, exporting MDSS byte/ESC/PCLK/VSYNC/MDP clocks, four DP transmit blocks, PLLs, two GDSCs, and resets.
- This is a subsystem-local ABI for the display CC driver, not GCC. Study it by pipeline stage: AHB/core, DSI byte/esc, DP aux/link/pixel, then power/reset resources; risk is confusing similar DPTX instance clocks.

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-gcc.h`
- Very large Glymur GCC clock map covering PCIe 0-6, USB2/USB3/USB4 families, UFS PHY, AV1E/EVA, display/camera/video/GPU buses, QUPV3 OOB plus wrapper clocks, and more.
- This excerpt contains only clocks, so resets/GDSCs likely live elsewhere or are not yet exposed here. Risks are high: many transport controllers share the same naming template, and several pipe/div/refclk variants differ only by a suffix.

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-gpucc.h`
- Glymur GPU_CC binding with CX/GX/GMU/hub/memnoc clocks, PLL0, one CX GDSC, and reset lines.
- The asymmetry is notable: GX-related clocks exist but only a CX GDSC is defined here. Consumers must not infer missing domains; use only the explicit indices exposed by the file.

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-tcsr.h`
- Minimal TCSR clockref binding for Glymur, exporting enable IDs for EDP, PCIe, USB2, USB3, and USB4 reference clocks.
- Integration role is straightforward: DT nodes can request/refcount these reference enables via the TCSR clock provider. Risk is low, but the small table makes renumbering particularly ABI-visible.

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-videocc.h`
- Glymur VIDEO_CC binding for MVS0/MVS0C/MVS1 clocks, div/freerun/shift auxiliaries, PLL0, sleep/XO clocks, GDSCs, and resets.
- Study notes: there are three parallel resource namespaces here (clock, power domain, reset), each starting at zero. The main risk is crossing those namespaces when wiring DT properties.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-msm8998.h`
- Legacy MSM8998 GPU_CC ABI with GPUPLL0, GFX3D/RBCPR/RBBMTIMER/ISENSE sources and branches, four resets, and CX/GX GDSCs.
- GDSC numbering starts at `1`, not `0`, which is a visible quirk. That makes this file worth extra caution when comparing against newer GPU_CC headers that do start at zero.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sc7180.h`
- Small SC7180 GPU_CC binding exposing PLL1, AHB/CRC/GMU/CXO/GMU source clocks and CX/GX power domains.
- There are no reset indices here, so consumers only get clock and GDSC IDs. Study note: this is an intentionally minimal GPU provider compared with later SoCs.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sc7280.h`
- SC7280 GPU_CC header with PLL0/1, hub clocks/dividers, GMU/GX clocks, HLOS1 SMMU vote clock, and CX/GX GDSCs.
- It is a mid-generation GPU binding where hub/internal clocks become first-class ABI. Risks are mostly semantic: hub/div vote clocks are easy to misread as direct render clocks.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sc8280xp.h`
- SC8280XP GPU_CC clock map adding freq-measure and VSENSE support on top of the usual PLL/GMU/hub/CXO clocks, plus CX/GX GDSCs.
- It is still compact relative to GCC, but more featureful than SC7280. Study the file as a control-plane binding for GMU/hub/power rather than a full shader-clock topology.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sdm660.h`
- SDM660 GPU_CC binding with two GPU PLLs, GFX3D/RBCPR/RBBMTIMER clocks, CX/GX GDSCs, and four resets.
- This older header uses short, hardware-centric names and a small resource set. The main risk is assuming one-to-one correspondence with later `GPU_CC_*` naming schemes; it is structurally similar but not nomenclature-compatible.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sdm845.h`
- Minimal SDM845 GPU_CC ABI exposing CX GMU/CXO/GMU source/PLL1, three resets, and CX/GX GDSCs.
- This is one of the leanest GPU_CC headers in the set. Dependencies are simple, but the sparse surface means any renumbering would be immediately ABI-breaking for DTs.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm6350.h`
- SM6350 GPU_CC binding with PLL0/1, ACD/CX/GX/GMU/GFX3D clocks, a separate `CLK_HW` namespace (`GPU_CC_CRC_DIV`), and CX/GX GDSCs.
- The `CLK_HW` section is the main trap: it reuses `0` in its own namespace and is not interchangeable with the main clock IDs. Keep the four namespaces separate: clocks, `CLK_HW`, GDSCs, and any external reset definitions.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm8150.h`
- SM8150 GPU_CC header for AHB/APB/GMU/CXO/GX GMU/PLL1 clocks, six reset lines, and CX/GX GDSCs.
- It acts as the stable DT ABI for the GPU control block. Risks are low if kept namespace-separated, but the `GFX3D_AON`, `SPDM`, and `GX` reset names deserve careful matching to driver expectations.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm8250.h`
- SM8250 GPU_CC binding similar to SM8150 but with an added HLOS1 GPU SMMU vote clock and reset set including ACD.
- Important for integration because later SoCs start depending on SMMU vote clocks as explicit DT resources. Risk is straightforward ABI drift if older DTs are copied onto this platform without adjusting IDs.

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm8350.h`
- SM8350 GPU_CC exposes a richer internal topology: hub clocks/dividers, QDSS taps, freq-measure, GMU/GX/VSENSE, PLL0/1, resets, and CX/GX GDSCs.
- Study this as a modern GPU control/observability binding rather than only a render-clock list. The repeated internal support clocks are easy to ignore, but they are explicit ABI entries.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq-cmn-pll.h`
- Tiny CMN PLL binding for IPQ9574, exporting a core PLL clock and derived XO/sleep/PCS/NSS/PPE/Ethernet outputs.
- Integration role is to let DT reference common PLL outputs as ordinary clocks. Risk is minimal, but these low-cardinality files make numeric stability especially important.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5018-cmn-pll.h`
- Equivalent CMN PLL header for IPQ5018 with only core, XO, sleep, and Ethernet 50 MHz outputs.
- Very small and purpose-built; there are no resets or domains. Study note: platform prefixing (`IPQ5018_*`) avoids collisions when several PLL headers are included together.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5210-gcc.h`
- IPQ5210 GCC clock binding focused on networking/router hardware: NSS, PCIe0/1, USB0, QUPV3, SDCC1, UNIPHY blocks, LPASS, QDSS, QPIC, and shared GPLL roots.
- This excerpt exposes clocks only, so resets/GDSCs are not part of this ABI surface here. Risks are typical IPQ ones: many bus clocks differ only by `M/S/AHB/AUX/PIPE/RCHNG` suffixes.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5332-gcc.h`
- Large IPQ5332 GCC header combining clocks with a very extensive reset/ARES table. It covers BLSP1, CE, NSS, multiple PCIe3 variants, QPIC, SDCC1, USB0, LPASS, QDSS, UNIPHY, and system fabrics.
- The reset namespace is unusually rich and includes both block resets and clock-domain ARES controls. Numeric gaps in the clock block look intentional/reserved; do not compact or reorder them during backports.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5424-cmn-pll.h`
- CMN PLL binding for IPQ5424 with core plus XO/sleep/PCS/NSS/PPE/Ethernet derived outputs.
- This is a straight DT ABI table with no extra resource types. Study note: its shape mirrors the IPQ9574 CMN PLL header, suggesting shared consumer patterns across IPQ platforms.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5424-gcc.h`
- IPQ5424 GCC clock map for four PCIe controllers, dual USB, SDCC1, QUPV3 serial blocks, NSS/QDSS/QPIC/LPASS, and related root clocks.
- This excerpt is clocks-only. Risks are mostly readability issues: inconsistent spacing and mixed legacy naming make source-vs-branch clock distinctions less obvious than on newer mobile SoCs.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5424-nsscc.h`
- NSS_CC binding for IPQ5424 covering CE/EIP/PPE/NSSNOC and MAC/RX/TX clocks for ports 1-3 plus XGMAC PTP reference clocks.
- It is a subsystem-local ABI for the NSS clock controller. The main study trick is to separate core NSS clocks from per-port MAC/RX/TX div/source triplets.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq6018-cmn-pll.h`
- Very small CMN PLL header for IPQ6018 with just the core clock and two bias PLL outputs.
- The output names indicate this provider is more of an internal distribution point than a broad peripheral tree. Risk is low but ABI stability is absolute because there are only three indices.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq8074-cmn-pll.h`
- Same compact CMN PLL pattern as IPQ6018: core clock plus bias PLL outputs for CC and NSS NOC.
- Integration is simple and narrow. Study note: these “bias PLL” headers are easy to overlook, but they are distinct providers from the main GCC.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq9574-gcc.h`
- Broad IPQ9574 GCC clock binding for six BLSP1 QUP/UART channels, four PCIe controllers, USB0, SDCC1, NSS/QDSS/QPIC/LPASS/crypto/UNIPHY fabrics, and many root/source clocks.
- It is clocks-only in this excerpt and mixes `GCC_*` outputs with unprefixed root/source identifiers. Main risks are naming inconsistency and the sheer number of similarly shaped transport clocks.

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq9574-nsscc.h`
- Large IPQ9574 NSS_CC ABI with CE/CLC/crypto/HAQ/IMEM, PPE, UBI32 cores and buses, per-port MAC/RX/TX clocks for ports 1-6, and XGMAC0-5 PTP references.
- This file is central for network datapath DT descriptions. The obvious risk is confusion between UBI source/div/core/bus clocks, which form several parallel index families.

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-cambistmclkcc.h`
- Camera BIST MCLK controller binding for Kaanapali, defining debug/test clocks, eight MCLK outputs, one PLL, and a sleep clock.
- This is a narrow subsystem provider likely used for test/bist camera clocking rather than the main camera fabric. Risks are low, but MCLK0-7 symmetry makes instance mixups easy.

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-camcc.h`
- Kaanapali CAM_CC binding with a very full camera fabric: CCI0-2, CSI0-5 timers, CSID/CSIPHY, ICP0/1, IFE-lite, IPE, OFE, TFE0-2, JPEG, multiple PLLs, GDSCs, and resets.
- The integration role is strong because many DT camera subnodes will reference this provider directly. Study by functional stage and keep fast/slow AHB, RT/NRT, and per-engine clock families separate to avoid symbol confusion.

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-dispcc.h`
- Kaanapali DISP_CC binding for MDSS AHB/byte/ESC/PCLK/VSYNC/MDP clocks, four DPTX instances with crypto/link/pixel clocks, PLL0-2, power domains, and resets.
- It is the display-side equivalent of CAM_CC: a flat ABI lookup table for a dedicated clock controller. Risks are repeated DPTX instance blocks and the extra “crypto” clocks per link.

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-gcc.h`
- Kaanapali GCC binding covering PCIe0, UFS PHY, USB3 primary, SDCC2/4, EVA/video, camera/display/GPU fabrics, PDM, and several QUPV3 wrappers including I2C-core and IBI-control resources, plus resets/GDSCs.
- This is a modern mixed-use GCC file with both common infrastructure and specialized serial-wrapper clocks. Risks come from inconsistent wrapper numbering and the coexistence of generic QUPV3 clocks with dedicated I2C-core symbols.

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-gpucc.h`
- Kaanapali GPU_CC binding with modern hub/GMU/CX/GX control clocks, PLL0, one CX power domain, and reset lines.
- Like Glymur, GX-related clocks exist without a separate GX GDSC entry here. Consumers should rely only on the exposed domain list, not on inferred symmetry.

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-gxclkctl.h`
- Tiny GX_CLKCTL binding exposing only two power-domain IDs: `GX_GDSC` and `GX_SLICE_GDSC`.
- Its whole role is DT `power-domains` lookup for a GPU slice controller. Because there are no clocks or resets, namespace separation is simple but critical.

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-videocc.h`
- Kaanapali VIDEO_CC binding for MVS0 family clocks, VPP sub-block clocks, PLL0-3, sleep/XO, several GDSCs, and reset/ARES resources.
- The file models multiple video sub-engines explicitly, not just one codec clock. Risk is confusing `MVS0`, `MVS0A`, `MVS0B`, `MVS0C`, and VPP0/1 resources when mapping DT nodes.

## `sources/bpf-next/include/dt-bindings/clock/qcom,lcc-ipq806x.h`
- Legacy LCC binding for IPQ806x audio/low-speed clocks: PLL4, MI2S, PCM, SPDIF, and `AHBIX`, plus one PCM reset.
- This is a small classic Qualcomm audio clock header. Study note: unlike newer CC headers, it uses plain functional names with no separate GDSC or source/branch comments.

## `sources/bpf-next/include/dt-bindings/clock/qcom,lcc-msm8960.h`
- MSM8960 LCC binding for MI2S, PCM, SlimBus, and separate codec/spare I2S mic/speaker clock chains.
- It is clocks-only and more topology-oriented than most GCC files. Risks are mainly semantic: each I2S path has OSR/div/bit-div/bit clocks, and their ordering matters to consumers.

## `sources/bpf-next/include/dt-bindings/clock/qcom,lpass-sc7280.h`
- Small LPASS binding for SC7280 exposing Q6SS AHBM/AHBS, LPI AXIM HS, and QDSP6 XO/sleep/core clocks.
- This is effectively a processor-subsystem clock ABI for the audio DSP complex. No resets or domains are included here.

## `sources/bpf-next/include/dt-bindings/clock/qcom,lpass-sdm845.h`
- Minimal SDM845 LPASS/QDSP clock binding with Q6SS AHBM/AHBS AON and QDSP6 XO/sleep/core clocks.
- It mirrors the SC7280 LPASS file but with the older AON naming. Risk is low; the main study point is that LPASS has its own provider distinct from GCC.

## `sources/bpf-next/include/dt-bindings/clock/qcom,lpassaudiocc-sc7280.h`
- SC7280 LPASS audio binding that actually contains three namespaces: `LPASS_AUDIO_CC` clocks, LPASS audio CSR register IDs, and `LPASS_AON_CC` clocks plus one AON GDSC.
- The overlapping zero-based numbering across those namespaces is the key risk. DT consumers must know which provider/API they are targeting before using an index.

## `sources/bpf-next/include/dt-bindings/clock/qcom,lpasscorecc-sc7180.h`
- SC7180 LPASS core CC binding for the digital PLL, external MCLK, primary/secondary LPAIF clocks, and SysNoC mport core clock, plus separate LPASS core and audio power-domain namespaces.
- This file is compact but multi-namespace. Study note: both power-domain groups start at zero because they describe different providers/classes, not a shared index space.

## `sources/bpf-next/include/dt-bindings/clock/qcom,lpasscorecc-sc7280.h`
- SC7280 LPASS core CC header for digital PLL outputs, core/LPM/ext-if/ext-MCLK clocks, SysNoC mport, and one LPASS core GDSC.
- Compared with SC7180 it has a cleaner single-domain layout and explicit `*_CLK_SRC` entries. Main risk is confusing external interface bit clocks with external master clocks during DT wiring.
