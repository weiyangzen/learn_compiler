## `sources/bpf-next/drivers/clk/qcom/gcc-x1e80100.c`
Purpose: SoC-wide Global Clock Controller driver for Qualcomm X1E80100. It instantiates the GCC clock tree, reset map, and GDSC power domains, then registers them as a `qcom_cc` provider for `qcom,x1e80100-gcc`.

Important symbols/configuration: the file is mostly data-driven. `DT_*` enums define external clock/PHY inputs from DT; `P_*` enums define internal parent IDs used by `parent_map` tables. Core roots are `gcc_gpll0/4/7/8/9` plus `gcc_gpll0_out_even`. Large sets of `clk_rcg2` sources define rate tables for GP, PCIe, QUPv3, SDCC, UFS, USB2/3/4, and PHY auxiliary clocks. `clk_regmap_phy_mux`, `clk_regmap_mux`, and `clk_regmap_div` nodes model PHY pipe/rx/sys muxing and post-dividers. Hundreds of `clk_branch` instances expose leaf gates. `gcc_x1e80100_gdscs` and `gcc_x1e80100_resets` publish power domains and resets indexed by the dt-binding header. `gcc_dfs_clocks` marks QUPv3 serial sources for DFS registration. `gcc_x1e80100_probe()` maps registers, registers DFS clocks, forces several branch clocks on, clears `GDSC_SLEEP_ENA_VOTE`, forces mem-core retention on two UFS branches, then calls `qcom_cc_really_probe()`.

Dependencies: Linux common clock framework, Qualcomm clock helpers (`clk-alpha-pll`, `clk-branch`, `clk-rcg`, mux/div helpers), `gdsc`, `reset`, regmap, platform bus, and `dt-bindings/clock/qcom,x1e80100-gcc.h`.

Integration role: this is the central board/SoC clock provider that many peripheral drivers depend on. It bridges GCC registers to DT clock/reset/GDSC IDs and also wires some PCIe/USB/UFS clocks to external PHY-provided inputs.

Risks: heavy register-offset duplication makes maintenance error-prone; many near-identical PCIe/USB4/QUP blocks can hide copy/paste mistakes. Correctness depends on alignment between array indices and dt-binding constants. Some clock trees cross between GCC-owned roots and external PHY sources, so probe ordering and DT wiring matter. The `F(...)` entries using values like `4.5`, `2.5`, or `1.5` deserve extra scrutiny because their semantics are not visible here.

Study notes: read this as a catalog rather than procedural code. Track one subsystem end-to-end: source PLL/parent map -> RCG -> optional mux/div -> branch gate -> GDSC/reset entries -> exported index in `gcc_x1e80100_clocks[]`.

## `sources/bpf-next/drivers/clk/qcom/gdsc.c`
Purpose: generic Qualcomm GDSC implementation that turns hardware power switches into Linux generic power domains.

Important symbols/configuration: `gdsc_check_status()` abstracts whether status is read from `gdscr`, `CFG_GDSCR`, or `gds_hw_ctrl`. `gdsc_toggle_logic()` is the main on/off sequencer: optional regulator enable, collapse-bit update, optional polling, and regulator disable on power-off. `gdsc_enable()` and `gdsc_disable()` add reset handling, clamp I/O handling, mem/peripheral retain bits, `RETAIN_FF_ENABLE`, and optional hardware-trigger mode. `gdsc_init()` programs wait timings, synchronizes software with already-on hardware, handles `ALWAYS_ON`/`VOTABLE`/`HW_CTRL`, and initializes `pm_genpd`. `gdsc_register()` allocates onecell domain data, resolves optional regulators, initializes each domain, and attaches subdomains; `gdsc_unregister()` removes them. `gdsc_gx_do_nothing_enable()` is a special helper for GPU GX domains controlled elsewhere.

Dependencies: regmap, regulators, reset controller API, generic PM domains, device-tree genpd provider registration.

Integration role: this file is the runtime engine behind the `struct gdsc` tables declared in SoC clock drivers such as `gcc-x1e80100.c` and the GPUCC drivers. Those drivers provide static metadata; this code performs the actual sequencing and exposes PM domains to consumers.

Risks: timing behavior is hardware-sensitive and encoded with short fixed `udelay()` and polling timeouts. `gdsc_poll_status()` calls `gdsc_check_status()` twice and treats any nonzero return as success inside the loop, so negative read errors are effectively ignored until timeout. Votable-domain shutdown intentionally skips polling in some cases, which avoids false failures but can hide transient state issues.

Study notes: the key fields from `struct gdsc` are `gdscr`, `gds_hw_ctrl`, `collapse_ctrl/mask`, `pwrsts`, `flags`, `cxcs`, resets, and optional regulator supply. Follow how each flag changes enable/disable sequencing.

## `sources/bpf-next/drivers/clk/qcom/gdsc.h`
Purpose: shared definition of Qualcomm GDSC descriptors and public registration helpers.

Important symbols/configuration: `struct gdsc` embeds `generic_pm_domain` and the register metadata needed by `gdsc.c`: control/status offsets, optional alternate collapse control, hardware-trigger register, clamp-I/O control, retention control register list (`cxcs`), transition wait values, allowable power states (`PWRSTS_OFF`, `PWRSTS_RET`, `PWRSTS_ON` and combinations), reset metadata, and optional regulator supply. Flags such as `VOTABLE`, `CLAMP_IO`, `HW_CTRL`, `SW_RESET`, `POLL_CFG_GDSCR`, `ALWAYS_ON`, `RETAIN_FF_ENABLE`, and `HW_CTRL_TRIGGER` define sequencing features. `struct gdsc_desc` is the bulk-registration container. Prototypes expose `gdsc_register()`, `gdsc_unregister()`, and `gdsc_gx_do_nothing_enable()` behind `CONFIG_QCOM_GDSC`.

Dependencies: generic PM domains, regmap/regulator/reset-controller forward declarations, kernel config guard.

Integration role: this header is the ABI between SoC-specific clock drivers that declare power domains and the generic GDSC implementation that registers/manages them.

Risks: many behavior switches are bitflag-driven, so incorrect flag combinations in SoC tables can silently change power sequencing. Several members are raw register offsets or pointer lists with little type-level protection.

Study notes: when reading a clock controller driver, every `struct gdsc` literal should be mapped back to these fields to understand what `gdsc.c` will actually do.

## `sources/bpf-next/drivers/clk/qcom/gpucc-glymur.c`
Purpose: GPU clock-controller driver for the Qualcomm “Glymur” GPU block. It defines GPU PLLs, root generators, branch clocks, one GDSC, resets, and critical always-on CBCRs.

Important symbols/configuration: `gpu_cc_pll0` is a Taycan/Eko-T alpha PLL configured for 1150 MHz by `gpu_cc_pll0_config`; `gpu_cc_pll0_out_even` exposes a post-divided output. Parent maps allow switching between TCXO, global PLL0 inputs, and local GPU PLL outputs. `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, and `gpu_cc_hub_clk_src` are the main RCGs; `gpu_cc_hub_div_clk_src` feeds hub/AHB branches. Branch clocks cover GMU, hub, GX/CX support clocks, SMMU vote, sleep, and debug/measurement paths. `gpu_cc_cx_gdsc` models the CX power domain with `POLL_CFG_GDSCR | RETAIN_FF_ENABLE`. `gpu_cc_glymur_driver_data` lists the alpha PLL and critical CBCRs that should stay enabled. Probe is trivial: `qcom_cc_probe()` with the descriptor.

Dependencies: common Qualcomm clock support (`common.h`, PLL/RCG/branch helpers), GDSC framework, reset framework, regmap, and `dt-bindings/clock/qcom,glymur-gpucc.h`.

Integration role: a narrow per-IP provider for GPU clocks/resets/power on a larger SoC. Compared with GCC, it manages only the GPU-local clock tree and relies on parent clocks supplied externally through DT indices.

Risks: `gpu_cc_parent_data_1` maps both `P_GPU_CC_PLL0_OUT_MAIN` and `P_GPU_CC_PLL0_OUT_ODD` to `&gpu_cc_pll0.clkr.hw`, so “odd” is not independently modeled in this excerpt. Frequency tables again use fractional divisors like `1.5`, which need correct macro semantics elsewhere. Only the CX GDSC is described; GX handling is outside this file.

Study notes: this is a compact example of Qualcomm CC structure: local PLL -> RCGs -> branches -> exported arrays -> `qcom_cc_desc` -> `qcom_cc_probe()`.

## `sources/bpf-next/drivers/clk/qcom/gpucc-kaanapali.c`
Purpose: GPU clock-controller driver for the Qualcomm “Kaanapali” GPU block. It is structurally similar to `gpucc-glymur.c` but with a different PLL configuration, clock inventory, and timing details.

Important symbols/configuration: `gpu_cc_pll0` uses Taycan/Eko-T settings for 950 MHz, with `cal_l` present in `gpu_cc_pll0_config`. A single parent map covers TCXO, local PLL outputs, and global PLL0 sources. Main roots are `gpu_cc_gmu_clk_src` and `gpu_cc_hub_clk_src`; both set `hw_clk_ctrl = true`, unlike the Glymur file. Branches cover AHB, CX/GX GMU, hub AON/CX-int, SMMU vote, demet, DPM, and memnoc. `gpu_cc_cx_gdsc` again represents the CX domain, but its `clk_dis_wait_val` is `0x8` rather than `0xf`. Critical CBCRs differ from Glymur and include `GPU_CC_RSCC_HUB_AON_CLK`.

Dependencies: same Qualcomm clock/GDSC/reset infrastructure as the Glymur driver, plus `dt-bindings/clock/qcom,kaanapali-gpucc.h`.

Integration role: another per-GPU clock provider using the shared `qcom_cc_probe()` path; it exports GPU-local resources tailored to the Kaanapali hardware instance.

Risks: notable drift from the Glymur variant is easy to miss because the files are highly similar. `hw_clk_ctrl = true` on the RCGs changes ownership/behavior and should be considered when comparing bring-up issues across targets. As with the other driver, fractional divisors in rate tables and lack of visible GX domain definition are points to inspect further.

Study notes: compare this file directly against `gpucc-glymur.c` to isolate hardware-family deltas: PLL programming, available branch clocks, critical CBCRs, and GDSC timing.
