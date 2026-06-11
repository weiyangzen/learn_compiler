## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt7988-clk.h`
Purpose: DT clock ID catalog for MediaTek MT7988, split by provider block (`APMIXEDSYS`, `TOPCKGEN`, `MCUSYS`, `INFRACFG_AO`, `INFRACFG`, `ETHDMA`, `SGMIISYS_*`, `ETHWARP`, `XFIPLL`). Important symbols are flat numeric IDs like `CLK_TOP_NETSYS_SEL`, `CLK_INFRA_USB_XHCI`, and per-block count sentinels such as `CLK_ETHDMA_NR_CLK`.
Dependencies/integration: consumed by DT nodes and MT7988 clock drivers that index muxes, gates, PLL outputs, and Ethernet/PCIe/USB fabrics by integer ID. Risks/study notes: IDs are block-local, not globally unique; sections with similar names (`*_SEL`, `*_CK`, `*_EN`) distinguish mux outputs vs gateable leaf clocks, so mixing them would misaddress driver tables.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt8188-clk.h`
Purpose: large MT8188 binding header enumerating clock IDs across top clockgen, infra/peri, PLLs, multimedia, ISP, camera, VDEC/VENC, and display domains. Important symbols include the very large `CLK_TOP_*` space ending at `CLK_TOP_NR_CLK`, per-subsystem sentinels (`*_NR_CLK`), and wrapper-specific I2C clock groups such as `CLK_IMP_IIC_WRAP_C_*`.
Dependencies/integration: ties DT clock specifiers to subsystem drivers for a complex SoC with many independent clock providers. Risks/study notes: this file mixes root clocks, mux selections, fractional/divided PLL outputs, and gate clocks in one namespace per provider; the repeated “LARB/GALS/ASYNC” naming is a clue to interconnect and memory path dependencies that clock drivers must preserve.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt8196-clock.h`
Purpose: MT8196 binding header for an especially broad clock topology spanning `CKSYS`, `CKSYS_GP2`, multiple PLL groups, VLP clocks, display/overlay/MDP/video encode/decode, PCIe/UFS, and audio/video islands. Important symbols are grouped by provider (`CLK_TOP_*`, `CLK_TOP2_*`, `CLK_APMIXED*`, `CLK_VLP_*`, `CLK_MM*`, `CLK_OVL*`, `CLK_VDE*`, `CLK_VEN*`, `CLK_MDP*`) with no shared sentinel pattern everywhere.
Dependencies/integration: expected to back multiple clock-controller instances and power/clock domains in DT. Risks/study notes: provider-local numbering means the same numeric value appears in many groups; there are also single-clock PLL-control sections (`CLK_CCIPLL`, `CLK_CPLL_ARMPLL_LL`, etc.) that likely map to dedicated providers rather than the main topckgen tables.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt8365-clk.h`
Purpose: MT8365 clock binding set covering PLL outputs and muxes plus infra, audio, MIPI CSI PHY, MCU, GPU, multimedia, image, video, and APU domains. Important symbols include `CLK_TOP_*` for both source clocks and selectors, `CLK_IFR_*` for infra gates, and many `*_NR_CLK` sentinels.
Dependencies/integration: consumed by DT clock consumers and provider drivers that must map these IDs onto top-level muxes and subsystem gates. Risks/study notes: names distinguish source clocks (`*_D2`, `*_D4`) from selects (`*_SEL`) and gate bits (`*_EN`/domain-local names); APU, audio, and camera sections are separate providers, so cross-provider numeric reuse is expected.

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mtmips-sysc.h`
Purpose: compact binding header for older Ralink/MediaTek MIPS SoCs, with separate clock ID lists per chip family (`RT2880`, `RT305X`, `RT3352`, `RT3883`, `RT5350`, `MT7620`, `MT76X8`). Important symbols are per-family flat IDs like `RT305X_CLK_I2S` or `MT7620_CLK_PLL`.
Dependencies/integration: used by per-SoC sysc/clock drivers where each family exposes a different clock inventory. Risks/study notes: IDs restart from zero for each family, so consumers must pair the right header constants with the right compatible; similar peripheral names exist across families but the presence/ordering differs.

## `sources/bpf-next/include/dt-bindings/clock/meson8-ddr-clkc.h`
Purpose: minimal binding header for Meson8 DDR clock controller IDs. Important symbols are only `DDR_CLKID_DDR_PLL_DCO` and `DDR_CLKID_DDR_PLL`.
Dependencies/integration: used where DT needs to refer specifically to DDR PLL outputs rather than the main Meson clock tree. Risks/study notes: no include guard is present; the file is tiny, but multiple inclusion relies on identical macro definitions being harmless.

## `sources/bpf-next/include/dt-bindings/clock/meson8b-clkc.h`
Purpose: full Meson8b clock tree ID list covering PLLs, fabric clocks, peripheral gates, video pipeline clocks, Mali/VPU/VDEC clocks, and derived dividers/selectors. Important symbols include foundational roots (`CLKID_PLL_*`, `CLKID_FCLK_DIV*`), large gate ranges (`CLKID_UART0`, `CLKID_USB0`, etc.), and many derived video/audio clock chain nodes (`CLKID_VCLK*`, `CLKID_CTS_*`).
Dependencies/integration: this is the ABI between DT and the Meson8b clock controller driver’s internal clock array ordering. Risks/study notes: numbering is sparse in places (`129/130`, `188` skipped) and mixes composite clock pieces with end-user leaf clocks, so reordering or assuming continuity would break DT compatibility.

## `sources/bpf-next/include/dt-bindings/clock/microchip,lan966x.h`
Purpose: LAN966x clock ID definitions for generated clocks and a few gate-only clocks. Important symbols are `GCK_ID_*`, `GCK_GATE_*`, and the aggregate `N_CLOCKS`.
Dependencies/integration: likely used by a single LAN966x clock provider where IDs 0-13 are programmable/generated outputs and 14-17 are simple gates. Risks/study notes: the mixed prefixing (`GCK_ID_` vs `GCK_GATE_`) signals two clock classes sharing one numbering space.

## `sources/bpf-next/include/dt-bindings/clock/microchip,mpfs-clock.h`
Purpose: PolarFire SoC binding header defining MSS top-level clocks plus a separate Clock Conditioning Circuitry (CCC) ID space. Important symbols include bus/root IDs (`CLK_CPU`, `CLK_AXI`, `CLK_AHB`), peripheral IDs through `CLK_CFM`, PLL tap IDs (`CLK_MSSPLL*`), and the independent `CLK_CCC_*` namespace.
Dependencies/integration: DT consumers must bind to the appropriate provider instance, since MSS and CCC clocks use separate numbering schemes in one file. Risks/study notes: `CLK_MSSPLL` aliases `CLK_MSSPLL0`; that aliasing is intentional ABI, so drivers should not treat them as distinct clocks.

## `sources/bpf-next/include/dt-bindings/clock/microchip,pic32-clock.h`
Purpose: PIC32 binding constants for oscillator, PLL, system, peripheral bus, and reference output clocks. Important symbols are simple ordered outputs like `POSCCLK`, `PLLCLK`, `PB1CLK`..`PB7CLK`, `REF1CLK`..`REF5CLK`, and `MAXCLKS`.
Dependencies/integration: suitable for a provider that exposes fixed output indices rather than many named gate registers. Risks/study notes: this is an output-index ABI, not a detailed gate tree; consumers should not infer topology from the numbering.

## `sources/bpf-next/include/dt-bindings/clock/microchip,sparx5.h`
Purpose: very small SPARX5 clock ID set for core, DDR, CPU/ARM auxiliary clocks, and SyncE. Important symbols are `CLK_ID_CORE` through `CLK_ID_SYNCE`, plus `N_CLOCKS`.
Dependencies/integration: likely one clock provider with a tiny fixed clock array. Risks/study notes: no per-block scoping exists, so these IDs are only meaningful for the SPARX5 provider.

## `sources/bpf-next/include/dt-bindings/clock/mobileye,eyeq5-clk.h`
Purpose: Mobileye EyeQ family binding header combining several SoC variants in one file: EyeQ5 central/peripheral PLLs and descendants, EyeQ6L central PLLs, EyeQ6H central/west/south/accelerator domains. Important symbols are grouped by variant prefixes (`EQ5C_*`, `EQ6LC_*`, `EQ6HC_*`).
Dependencies/integration: consumers must use variant-specific compatible/provider pairings; numeric spaces restart per variant and per domain. Risks/study notes: this is not one unified clock namespace, and child clocks are explicitly documented by comments rather than separate providers.

## `sources/bpf-next/include/dt-bindings/clock/mobileye,eyeq6lplus-clk.h`
Purpose: EyeQ6L Plus clock IDs for CPU, DDR, peripheral, VDI, and accelerator-related clocks. Important symbols progress from PLL roots (`EQ6LPC_PLL_*`) to domain outputs (`EQ6LPC_CPU_OCC`, `EQ6LPC_PER_*`, `EQ6LPC_VDI_OCC`).
Dependencies/integration: likely used by a single EyeQ6L+ controller exposing both PLL roots and downstream derived clocks. Risks/study notes: naming makes hierarchy explicit; consumers should not assume all IDs are independently gateable.

## `sources/bpf-next/include/dt-bindings/clock/mpc512x-clock.h`
Purpose: public clock index ABI for MPC512x, covering system/root clocks, display/video, storage, USB, CAN, PSC serial/audio blocks, and clock outputs. Important symbols include `MPC512x_CLK_DUMMY`, many PSC per-port clocks, and `MPC512x_CLK_LAST_PUBLIC`.
Dependencies/integration: driver arrays can size or validate against the last public index. Risks/study notes: `LAST_PUBLIC` being `64` suggests only part of the file is intended as stable public interface despite higher-numbered constants existing.

## `sources/bpf-next/include/dt-bindings/clock/mstar-msc313-mpll.h`
Purpose: output selector IDs for the MStar/SigmaStar MSC313 MPLL divider outputs. Important symbols are divisor-named IDs like `MSTAR_MSC313_MPLL_DIV2` through `DIV10`.
Dependencies/integration: consumers reference specific MPLL divided outputs rather than arbitrary numeric clocks. Risks/study notes: numbering starts at `1`, not `0`, so code assuming zero-based indexing would be wrong.

## `sources/bpf-next/include/dt-bindings/clock/mt2701-clk.h`
Purpose: MT2701 binding header spanning top clocks, PLLs, DDRPHY, infra, peri, audio, MM, image, video decode, HIF, Ethernet, G3D, and BDP domains. Important symbols are rich `CLK_TOP_*` derived clocks and selectors plus many subsystem-local `*_NR` terminators.
Dependencies/integration: maps DT clock specifiers to numerous provider blocks across multimedia-heavy MT2701 hardware. Risks/study notes: numbering often starts at `1` in subsystem sections rather than `0`; consumers/drivers must respect the exact ABI rather than normalize indexes.

## `sources/bpf-next/include/dt-bindings/clock/mt2712-clk.h`
Purpose: MT2712 binding header with separate `APMIXEDSYS`, `TOPCKGEN`, infra/peri, MCU, multimedia, image, BDP, VDEC/VENC, and JPEG decode groups. Important symbols include top muxes and APLL divider/powerdown entries, plus many MM/display/video clocks.
Dependencies/integration: designed for multiple provider instances and a broad multimedia/display pipeline. Risks/study notes: this file interleaves clock sources, mux selects, enable bits, and divider controls; names like `*_EN`, `*_SEL`, and `*_PDN*` should be read literally rather than as interchangeable clocks.

## `sources/bpf-next/include/dt-bindings/clock/mt6765-clk.h`
Purpose: MT6765 binding definitions for fixed/top/apmixed/infra/audio/MIPI/MM/image/video/camera domains. Important symbols include the `CLK_TOP_*` source and selector space, infra gates under `CLK_IFR_*`, and small subsystem blocks with `NR_CLK`.
Dependencies/integration: supports DT consumers across modem-adjacent infra, multimedia, and camera subsystems. Risks/study notes: `FIX Clks` and `TOPCKGEN` are both present, so root `CLK_TOP_CLK26M` and later derived clocks coexist; file is organized by provider, not by consumer subsystem.

## `sources/bpf-next/include/dt-bindings/clock/mt6779-clk.h`
Purpose: MT6779 clock binding header for topckgen, apmixed, camera, infra, GPU, image, IPE, MM, VDEC/VENC, and audio. Important symbols include expansive `CLK_TOP_*` PLL-derived outputs and selector clocks, plus multimedia subsystem gates.
Dependencies/integration: used by the MT6779 clock framework to keep array positions stable across many providers. Risks/study notes: many groups start at `1`, leaving `0` unused; that is ABI-relevant and likely mirrors hardware bit layouts or historical kernel ordering.

## `sources/bpf-next/include/dt-bindings/clock/mt6797-clk.h`
Purpose: MT6797 binding header covering top muxes and derived clocks, apmixed PLLs, infra, image, MM, VDEC, and VENC. Important symbols use a mux-centric naming style (`CLK_TOP_MUX_*`) unlike later MTK headers.
Dependencies/integration: indicates the driver likely models top clocks primarily as selectable mux outputs plus named PLL divisions. Risks/study notes: compared with later MTK files, this one is narrower and more mux-focused; the distinction between `*_MUX_*` and direct PLL/divider outputs is central to understanding the tree.

## `sources/bpf-next/include/dt-bindings/clock/mt7621-clk.h`
Purpose: MT7621 router SoC clock IDs covering root frequencies and peripheral clocks. Important symbols include base rates (`MT7621_CLK_50M`..`270M`) and peripheral gates (`HSDMA`, `FE`, `PCIE*`, `CRYPTO`, `SHXC`), ending at `MT7621_CLK_MAX`.
Dependencies/integration: likely one provider offering both fixed-rate roots and gateable peripherals. Risks/study notes: this is a flat namespace with no provider subdivision, so the driver likely exposes a single array indexed exactly by these constants.

## `sources/bpf-next/include/dt-bindings/clock/mt7622-clk.h`
Purpose: MT7622 binding header for top clocks, infra, peri, apmixed, audio, SSUSB, PCIe/SATA, Ethernet, and SGMII blocks. Important symbols include interface-related roots (`PCIE*_PIPE_EN`, `SSUSB_*`, `SATA_*`) and many top-level selectors/dividers.
Dependencies/integration: supports router/network SoC clocking across Ethernet, storage, and audio domains. Risks/study notes: `*_PD` in infra/peri sections appears to denote gate/powerdown-style clocks rather than muxes; PCIe, SSUSB, and SGMII each have their own compact provider-local ID spaces.

## `sources/bpf-next/include/dt-bindings/clock/mt7629-clk.h`
Purpose: MT7629 clock binding definitions for top/infra/peri/apmixed and networking/PCIe/USB blocks. Important symbols are similar to MT7622 but pared down, with `CLK_TOP_*` selectors and small `SSUSBSYS`, `PCIESYS`, `ETHSYS`, `SGMIISYS` gate groups.
Dependencies/integration: used in DT for a network-centric SoC where USB, PCIe, and Ethernet clock providers are separate. Risks/study notes: close naming parity with MT7622 helps comparison, but IDs and available clocks differ; reuse across SoCs would be unsafe.

## `sources/bpf-next/include/dt-bindings/clock/mt7986-clk.h`
Purpose: MT7986 binding header for PLLs, top clockgen, infra, dual SGMII blocks, and Ethernet gates. Important symbols include router-oriented clocks such as `CLK_TOP_NETSYS_*`, `CLK_TOP_U2U3_*`, and Ethernet WOCPU gates.
Dependencies/integration: targeted at the MT7986 networking platform, tying DT to clock providers for flash, PCIe, USB, SGMII, and Ethernet datapaths. Risks/study notes: compared with MT7988, this file is smaller and flatter; per-block counts are not present everywhere, so driver table sizing must come from provider code, not this header.

## `sources/bpf-next/include/dt-bindings/clock/mt8135-clk.h`
Purpose: older MT8135 binding header with top, apmixed, infra, and peri clock IDs. Important symbols mix fixed PLL-derived rates (`MAINPLL_*`, `UNIVPLL_*`) with mux selectors (`CLK_TOP_*_SEL`) and classic peripheral gates.
Dependencies/integration: serves as a stable DT ABI for an early MediaTek common clock driver generation. Risks/study notes: numbering begins at `1` in all major groups; this older style often encodes only public/exported clocks, not every internal node.

## `sources/bpf-next/include/dt-bindings/clock/mt8167-clk.h`
Purpose: MT8167 extension header built on top of MT8516 by direct inclusion and additive IDs. Important symbols are computed offsets like `CLK_APMIXED_TVDPLL (CLK_APMIXED_NR_CLK + 0)` and similar `CLK_TOP_*` additions, plus native `MFGCFG`, `MMSYS`, `IMGSYS`, and `VDECSYS` groups.
Dependencies/integration: explicitly depends on [`mt8516-clk.h`](sources/bpf-next/include/dt-bindings/clock/mt8516-clk.h), reusing its ABI and appending MT8167-only clocks. Risks/study notes: this inheritance model means `CLK_*_NR_CLK` in the base header are part of the offset contract; changing the base would cascade into this file.

## `sources/bpf-next/include/dt-bindings/clock/mt8173-clk.h`
Purpose: MT8173 binding header covering top/apmixed/infra/peri plus image, MM, VDEC, VENC, and VENCLT domains. Important symbols include many PLL-derived video/display clocks and APLL divider exports for audio.
Dependencies/integration: used by multiple MT8173 clock controllers, especially for multimedia/display bring-up. Risks/study notes: top-level numbering is dense and historical; subsystem groups again start at `1`, so the constants are ABI labels, not necessarily direct bit positions.

## `sources/bpf-next/include/dt-bindings/clock/mt8183-clk.h`
Purpose: MT8183 binding header for apmixed, topckgen, camera, infra, peri, GPU, image, MM, video, audio, IPU, and MCU domains. Important symbols include `CLK_TOP_MUX_*` top selectors and multiple IPU-specific provider groups.
Dependencies/integration: reflects a heterogeneous SoC where accelerator/IPU domains are first-class clock providers in DT. Risks/study notes: several near-duplicate infra/audio blocks resemble MT6779; care is needed not to transpose IDs between related SoCs.

## `sources/bpf-next/include/dt-bindings/clock/mt8186-clk.h`
Purpose: MT8186 binding header spanning MCUSYS, topckgen, infra AO, apmixed, I2C wrapper, GPU, MM, WPE, image, video, camera, MDP, and IPE domains. Important symbols include broad top mux coverage, per-wrapper I2C IDs, and modern multimedia pipeline blocks (`WPESYS`, `MDPSYS`).
Dependencies/integration: binds DT consumers to many independent controller nodes and subsystem gates. Risks/study notes: `INFRACFG_AO` is very large and includes both genuine peripheral clocks and bus/interface clocks; names such as `*_SRC`, `*_SELF`, and `*_BCLK` matter for selecting the right consumer parent.

## `sources/bpf-next/include/dt-bindings/clock/mt8192-clk.h`
Purpose: MT8192 clock IDs for topckgen, infra, pericfg, apmixed, SCP ADSP, multiple I2C wraps, audio, MSDC, GPU, MM, image, video, camera, IPE, and MDP. Important symbols include wide selector coverage in `CLK_TOP_*_SEL`, explicit APLL divider exports, and multiple provider-local blocks for storage and camera.
Dependencies/integration: matches a highly partitioned clock topology with distinct provider instances. Risks/study notes: there are separate `VDECSYS_SOC` and `VDECSYS` groups, plus multiple I2C wrapper providers; consumer/provider matching is essential because IDs repeat across providers.

## `sources/bpf-next/include/dt-bindings/clock/mt8195-clk.h`
Purpose: MT8195 binding header defining one of the largest MediaTek clock maps here: top clocks, infra AO, PLLs, SCP ADSP, pericfg, I2C wraps, GPU, multiple VPP/WPE/IMG/CAM/VDEC/VENC/VDO domains. Important symbols include massive `CLK_TOP_*` exports and numerous multimedia/display subsystem-local IDs with `NR_CLK`.
Dependencies/integration: intended for many DT clock providers spanning audio, camera, video, display, interconnect, storage, and USB/PCIe. Risks/study notes: the file mixes root PLLs, mux outputs, clocks for async links/relays/gals, and leaf gates; understanding provider grouping is more important than the absolute numeric values.

## `sources/bpf-next/include/dt-bindings/clock/mt8516-clk.h`
Purpose: MT8516 base binding header for apmixed, infra, topckgen, and audsys clocks. Important symbols include a large `CLK_TOP_*` space with both root/divided clocks and selector outputs, plus audio-specific divider exports.
Dependencies/integration: foundational for MT8516 itself and reused by MT8167 via inclusion. Risks/study notes: because another header extends this one by offset, its `*_NR_CLK` values are externally significant and effectively frozen ABI.

## `sources/bpf-next/include/dt-bindings/clock/nuvoton,ma35d1-clk.h`
Purpose: comprehensive MA35D1 clock binding header covering oscillators, PLLs, CPU/system buses, AXI/AHB/APB peripherals, muxes, dividers, and gates. Important symbols are grouped by function (`HXT`, `SYSPLL`, `CA35CLK_MUX`, `USBPHY0`, `UART0_MUX`, `UART0_DIV`, `UART0_GATE`, etc.) and capped by `CLK_MAX_IDX`.
Dependencies/integration: clearly designed for a composite clock driver exposing separate mux/divider/gate nodes all addressable from DT. Risks/study notes: unlike many other files, this header exports internal composite components directly; consumers and provider code must agree on whether a specifier names a parent select, divider, or final gate.

## `sources/bpf-next/include/dt-bindings/clock/nuvoton,npcm7xx-clock.h`
Purpose: NPCM7xx binding constants for a small set of SoC clocks such as CPU, bus, graphics, UART, MMC, SPI, PCI, and reference/bypass clocks. Important symbols are `NPCM7XX_CLK_*` and `NPCM7XX_NUM_CLOCKS`.
Dependencies/integration: likely one provider exposing an indexed array of fixed/composite clocks. Risks/study notes: this is a flat namespace with no explicit divider/gate decomposition, so it reads as a consumer-facing exported clock list.

## `sources/bpf-next/include/dt-bindings/clock/nuvoton,npcm845-clk.h`
Purpose: NPCM8XX/NPCM845 successor header expanding the NPCM7xx model with extra UART, SPI, reset/RCP-related, pre-divider, ATB, and thermal clocks. Important symbols are `NPCM8XX_CLK_*` up to `NPCM8XX_CLK_MCBYPCK`, with `NPCM8XX_NUM_CLOCKS` as the size boundary.
Dependencies/integration: same flat indexed-provider model as NPCM7xx, but with a larger ABI surface. Risks/study notes: the numbering is not compatible with the NPCM7xx file despite similar names; consumers must use the correct SoC-specific header.
