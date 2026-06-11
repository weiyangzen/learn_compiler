## `sources/bpf-next/drivers/clk/imx/clk-imx5.c`
- Purpose: early clock-tree bring-up for i.MX50/i.MX51/i.MX53 CCM blocks. It builds a shared IMX5 clock graph, then layers SoC-specific PLLs, muxes, gates, default parents/rates, and DT clock-provider registration.
- Important symbols/config: hard-coded PLL base addresses and `MXC_CCM_*` register-offset macros; parent-name tables like `standard_pll_sel[]`, `main_bus_sel[]`, `ipu_sel[]`; global `clk[IMX5_CLK_END]` and `clk_data`; `mx5_clocks_common_init()` for shared graph; `mx50_clocks_init()`, `mx51_clocks_init()`, `mx53_clocks_init()` registered via `CLK_OF_DECLARE`.
- Dependencies: Linux common clock framework, OF/iomap APIs, `dt-bindings/clock/imx5-clock.h`, SoC revision helpers (`mx51_revision()`, `mx53_revision()`, `imx_print_silicon_rev()`), and many `imx_clk_*` helpers from local `clk.h`.
- Integration role: this is the CCM root for the IMX5 family. Other drivers consume named clocks through the onecell provider and `clkdev` aliases such as `"cpu0"` and `"gpc_dvfs"`.
- Risks: heavy reliance on string-matched parent names and register bit positions; most `ioremap`, `of_iomap`, `clk_set_parent`, and `clk_set_rate` calls are not error-checked beyond `WARN_ON`; variant-specific wiring is easy to regress; the visible `ssi_apm_sels[] = { "ckih1", "lp_amp", "ckih2" }` spelling differs from the otherwise consistent `lp_apm` naming and is worth verifying.
- Study notes: read it in three layers: common tree, per-SoC additions, then boot-time policy changes. The `mx51` CCDR/CLPCR write sequence is a notable hardware workaround, not just normal clock registration.

## `sources/bpf-next/drivers/clk/imx/clk-imx6q.c`
- Purpose: full CCM/anatop clock implementation for the i.MX6Q/i.MX6DL/i.MX6QP family, including PLLs, PFDs, muxes, dividers, shared gates, DT clock-provider registration, and default runtime parent/rate policy.
- Important symbols/config: large parent tables (`periph_pre_sels[]`, `ldb_di_sels[]`, `ipu*_sels[]`, `cko*_sels[]`); `hws`/`clk_hw_data`; divider tables for ENET/post/video; SoC detection helpers `clk_on_imx6q()`, `clk_on_imx6qp()`, `clk_on_imx6dl()`; DT parsers `of_assigned_ldb_sels()` and `pll6_bypassed()`; LDB glitch-avoidance helpers `mmdc_ch1_disable()`, `mmdc_ch1_reenable()`, `init_ldb_clks()`; `disable_anatop_clocks()`.
- Dependencies: common clock `clk_hw` API, OF parsing, `imx6q-iomuxc-gpr` syscon bits, SoC revision APIs, DT bindings `imx6qdl-clock.h`, local IMX clock helpers including busy mux/divider, fixup mux/divider, LDB-special muxes, shared gate refcounting, and MMDC handshake masking.
- Integration role: this is the central clock topology for several i.MX6 variants. It exports a onecell provider, registers named aliases like `"enet_ref"`, and programs board-facing defaults for IPU/LDB, PCIe/LVDS, ENFC, CLKO, GPU, SPDIF, and USB PHY gate state.
- Risks: variant branching is dense and behavior changes materially across Q/DL/QP; LDB source switching must follow the exact workaround sequence or hardware can glitch/lock; ENET PLL bypass is treated as quasi-static because the framework cannot model all coupled outputs; many boot-time `clk_set_parent()`/`clk_set_rate()` calls ignore return codes.
- Study notes: trace from anatop PLLs/PFDs to CCM mux/divider layers, then to CCGR gates. The DT-assigned-clock parsing is important because some parents are fixed up before the clocks are even registered.

## `sources/bpf-next/drivers/clk/imx/clk-imx6sl.c`
- Purpose: clock initialization for i.MX6SL plus a WAIT-mode erratum workaround that temporarily lowers ARM speed to keep the ARM:IPG ratio within hardware limits.
- Important symbols/config: register/bit macros for `CCSR`, `CACRR`, `CDHIPR`, `PLL_ARM`; wait-mode constants like `ARM_WAIT_DIV_396M`; helper trio `imx6sl_get_arm_divider_for_wait()`, `imx6sl_enable_pll_arm()`, `imx6sl_set_wait_clk()`; standard `hws`/`clk_hw_data` setup in `imx6sl_clocks_init()`.
- Dependencies: OF/iomap, common clock framework, `clk/imx.h`, DT bindings `imx6sl-clock.h`, local IMX clock helpers including `imx_cscmr1_fixup` and MMDC handshake masking.
- Integration role: provides the onecell clock provider for 6SL and also exposes the low-power transition helper used to satisfy ERR005311 during WAIT entry/exit.
- Risks: the WAIT workaround uses busy-wait loops with no timeout; static saved state in `imx6sl_enable_pll_arm()` / `imx6sl_set_wait_clk()` assumes serialized use; correctness depends on exact live PLL/CCSR state when entering WAIT.
- Study notes: keep the power-management logic separate from the clock-tree registration when reading. Relative to `imx6q`, this file is structurally similar but has a smaller graph and a more explicit low-power hardware workaround.

## `sources/bpf-next/drivers/clk/imx/clk-imx6sll.c`
- Purpose: CCM/anatop clock bring-up for i.MX6SLL, covering PLL/PFD registration, mux/divider/gate graph construction, shared audio/SSI clocks, and boot-time reparenting to reach target bus rates.
- Important symbols/config: direct bypass clearing with `CCM_ANALOG_PLL_BYPASS` and `xPLL_CLR()` before clock registration; parent tables for AXI/periph/LDB/LCDIF/EPDC/SSI/SPDIF; `share_count_audio` and `share_count_ssi*`; single init entrypoint `imx6sll_clocks_init()` registered with `CLK_OF_DECLARE_DRIVER`.
- Dependencies: common clock framework, OF/iomap, DT bindings `imx6sll-clock.h`, local IMX helpers like `imx_get_clk_hw_by_name()`, `imx_mmdc_mask_handshake()`, and the `imx_clk_hw_*` constructor family.
- Integration role: exports the 6SLL clock provider and applies platform defaults, especially the periph-source switch used to move AXI/AHB to the intended operating points.
- Risks: several clock relationships are encoded only through parent-name strings; post-registration parent/rate changes are unchecked; some visible asymmetries deserve validation, especially `ldb_di1_div_sel` using the same register/shift pair as `ldb_di0_div_sel`, and `ldb_di1_sel` living at a different register location than `ldb_di0_sel`.
- Study notes: compare this file to `imx6sx`/`imx6ul`; it follows the same design vocabulary but is smaller and uses direct PLL bypass-bit clearing instead of initial `clk_set_parent()` calls.

## `sources/bpf-next/drivers/clk/imx/clk-imx6sx.c`
- Purpose: full clock-tree definition for i.MX6SX, including display, ENET, M4, QSPI, GPU, SAI/ESAI, and PCIe-related clocks, plus board-default clock programming after registration.
- Important symbols/config: broad selector tables (`enet_*`, `m4_*`, `lcdif*_*`, `qspi*_*`, `gpu_*`, `vid_*`, `cko*_*`); `share_count_*` refcounts for shared CCGR bits; `imx6sx_clocks_init()`; runtime DT probe of `/soc/bus@2200000/spba-bus@2240000/lcdif@2220000` to decide whether LCDIF1 parents were already assigned.
- Dependencies: OF/iomap, DT bindings `imx6sx-clock.h`, common `clk_hw` APIs, local IMX clock helpers, and optional USB PHY support.
- Integration role: installs the onecell provider and then programs operational defaults: EIM slow clock, LCDIF1 parent policy, LVDS/PCIe source, ENET AHB/reference clocks, audio tree rates, VADC parent, CAN parent, GPU source, and QSPI parents.
- Risks: the hard-coded LCDIF1 device-tree path is brittle; many policy changes happen after provider registration and mostly ignore return codes; shared-gate refcount correctness matters because multiple logical clocks map to one CCGR bit.
- Study notes: read the file as “registration first, policy second.” The post-init section is not incidental; it defines expected board behavior for several major subsystems.

## `sources/bpf-next/drivers/clk/imx/clk-imx6ul.c`
- Purpose: shared clock implementation for i.MX6UL and i.MX6ULL, with per-variant branches for SIM vs EPDC/ESAI blocks, ENET ref muxing, and differing peripheral gates.
- Important symbols/config: SoC probes `clk_on_imx6ul()` / `clk_on_imx6ull()`; large selector tables for CA7 secondary, periph, GPMI/BCH, SAI, SIM/EPDC, ENFC, LCDIF, CAN, and ENET GPR muxes; ENET pad-source tables `enet1_ref_sels_table[]` / `enet2_ref_sels_table[]`; `imx6ul_clocks_init()` builds both anatop and CCM portions.
- Dependencies: OF/iomap, DT bindings `imx6ul-clock.h`, IOMUXC GPR syscon support, common clock framework, local IMX helpers including GPR muxes and MMDC handshake masking, plus optional USB PHY support.
- Integration role: provides the UL/ULL onecell clock provider and boot-time policy for AHB/periph switching, perclk source, ENET ref clocks, CSI rate, CAN parent, SIM/EPDC parent, ENFC parent, and ENET pad-output selection.
- Risks: mixed UL/ULL branching makes the file easy to misread; several parent/rate updates are unchecked; some visible naming/parent choices should be verified, notably `IMX6UL_CLK_LDB_DI1_DIV_*` being derived from `"qspi1_sel"` and the absence of a visible `IMX6UL_CLK_LDB_DI1_SEL` registration in this excerpt.
- Study notes: study it as one file serving two close-but-not-identical SoCs. The late AHB/periph source switch is a key boot-time safety sequence, not just a cosmetic default.
