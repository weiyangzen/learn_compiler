## `sources/bpf-next/drivers/clk/qcom/clk-rpm.c`
Purpose: legacy Qualcomm RPM clock controller driver using `qcom_rpm_write()` against RPM active/sleep state channels. It models paired clocks where a normal clock and an active-only sibling share one RPM resource and must aggregate votes before writing hardware state.

Important symbols/configuration:
- `struct clk_rpm` carries RPM resource ID, optional XO buffer bit offset, `active_only`, cached `rate`, `enabled`, `branch`, and `peer`.
- `struct rpm_cc` owns the exported clock array plus XO buffer aggregation state guarded by `xo_lock`.
- Macro families `DEFINE_CLK_RPM`, `DEFINE_CLK_RPM_XO_BUFFER`, `DEFINE_CLK_RPM_FIXED` generate many static clock instances and paired active-only siblings.
- `clk_rpm_prepare()/unprepare()/set_rate()` implement vote aggregation: active vote is `max(this, peer)`, sleep vote is zeroed for active-only clocks, and `branch` clocks collapse rates to boolean enables.
- `clk_rpm_handoff()` pushes `INT_MAX` votes for most resources during probe to preserve bootloader/vendor state expectations.

Dependencies/integration:
- Depends on common clock framework (`clk_hw`, `clk_ops`), Qualcomm RPM MFD API, DT bindings `qcom-rpm.h` and `qcom,rpmcc.h`.
- Per-SoC descriptors (`rpm_clk_msm8660`, `rpm_clk_apq8064`, `rpm_clk_ipq806x`) map binding indices to the statically defined clocks.
- `rpm_clk_probe()` pulls the parent RPM handle from the parent device, initializes each clock, registers them, then exposes an OF clock provider.

Risks:
- Static clock objects are reused globally; state is mutable and relies on one driver instance per clock set.
- Error rollback in `clk_rpm_prepare()` only restores active vote, not sleep vote symmetry.
- `clk_rpm_set_rate()` updates `r->rate` only after both writes succeed, so failed writes preserve cache but may leave partial RPM state.
- `clk_rpm_handoff()` intentionally skips some IDs (`PLL_4`, `CXO_BUFFERS`); consumers need to understand those exceptions.

Study notes:
- This file is the clearest example of paired vote aggregation across active/sleep states.
- XO buffers are handled differently from rate-based clocks: they manipulate packed bitfields in one shared RPM resource instead of sending rate votes.

## `sources/bpf-next/drivers/clk/qcom/clk-rpmh.c`
Purpose: RPMh-era Qualcomm clock driver. It manages clocks backed by RPMh ARC/VRM resources and BCM resources, translating clock enable/rate requests into `rpmh_write()` / `rpmh_write_async()` TCS commands.

Important symbols/configuration:
- `struct clk_rpmh` stores resource name/address, fixed divider, on-value, state bitmasks, last-sent aggregate state, rate conversion `unit`, device pointer, and peer link.
- Macros `DEFINE_CLK_RPMH_ARC`, `DEFINE_CLK_RPMH_VRM`, `DEFINE_CLK_RPMH_BCM` generate large numbers of static clocks. ARC/VRM clocks come in normal + `_ao` sibling pairs with different valid state masks.
- `clk_rpmh_aggregate_state_send_command()` and `clk_rpmh_send_aggregate_command()` are the core: they merge local and peer state and only emit writes when a sleep/wake/active bit changes.
- BCM clocks use a distinct path: `clk_rpmh_bcm_set_rate()` stores vote magnitude in `aggr_state`, converts to `BCM_TCS_CMD(...)`, and only uses active-only RPMh state.
- Probe resolves `res_addr` and auxiliary conversion data from command DB via `cmd_db_read_addr()` / `cmd_db_read_aux_data()`.

Dependencies/integration:
- Depends on RPMh, TCS, command DB, and DT binding indices from `qcom,rpmh.h`.
- Large per-platform `clk_hw *` arrays define the ABI between DT clock IDs and concrete clocks.
- `clka_optional` lets some platforms silently drop missing `"clka*"` resources from cmd-db instead of failing probe.

Risks:
- Mutable static clock objects are shared across descriptors; runtime fields (`dev`, `res_addr`, `unit`, state caches) are written at probe.
- Optional handling only checks resource names starting with `"clka"`; other missing resources are fatal.
- BCM `unit` is only set if aux-data size matches `struct bcm_db`; otherwise rate math may run with zero/default unit depending on consumer behavior.
- `clk_rpmh_unprepare()` ignores the return path from `clk_rpmh_aggregate_state_send_command()`.

Study notes:
- This driver splits cleanly into two models: boolean state clocks (ARC/VRM) and bandwidth-style vote clocks (BCM).
- Command DB lookup is the key integration point; the static definitions are incomplete until probe patches in real RPMh addresses.

## `sources/bpf-next/drivers/clk/qcom/clk-smd-rpm.c`
Purpose: Qualcomm RPM-over-SMD clock controller for older platforms that talk to RPM through the SMD transport. It is structurally similar to `clk-rpm.c` but encodes requests in `struct clk_smd_rpm_req` and also bootstraps interconnect-managed clocks.

Important symbols/configuration:
- `struct clk_smd_rpm` mirrors the legacy RPM model: RPM resource type/key/ID, `active_only`, `branch`, `peer`, `enabled`, cached `rate`.
- Macro families such as `DEFINE_CLK_SMD_RPM`, `DEFINE_CLK_SMD_RPM_BRANCH`, `DEFINE_CLK_SMD_RPM_XO_BUFFER_PINCTRL` generate many paired clock definitions, including pinctrl-controlled XO buffer variants.
- `clk_smd_rpm_prepare()/unprepare()/set_rate()` aggregate peer votes exactly like `clk-rpm.c`, with branch clocks collapsing to 0/1.
- `clk_smd_rpm_enable_scaling()` sends enable requests to the RPM misc clock resource to turn on scaling support.
- `struct rpm_smd_clk_desc` includes `icc_clks`, `num_icc_clks`, and `scaling_before_handover` to coordinate with interconnect initialization.

Dependencies/integration:
- Uses `linux/soc/qcom/smd-rpm.h` transport/API and DT binding `qcom,rpmcc.h`.
- Probe order matters: optionally enable scaling, hand off all clock resources, hand off interconnect bootstrap clocks, then enable scaling if deferred, register clocks, and finally instantiate `"icc_smd_rpm"` platform device.
- The many SoC-specific arrays are the clock-provider ABI for DT consumers.

Risks:
- Static global `rpmcc_smd_rpm` and mutable static clock objects make driver state effectively singleton-style.
- Duplicate macro instantiations for names like `cnoc`/`snoc` rely on prefixed internal symbol names; readable but easy to mis-edit.
- Interconnect bootstrap is best-effort: failure to register `icc_smd_rpm` logs an error but leaves clocks registered.
- As with `clk-rpm.c`, rollback after a failed sleep vote only restores the active vote.

Study notes:
- Compared with `clk-rpm.c`, the extra design point is interconnect handoff; these clocks are not just ordinary leaf clocks.
- QDSS, XO buffer, bus, and branch definitions mainly differ by RPM key/resource type, not by control flow.

## `sources/bpf-next/drivers/clk/qcom/clk-spmi-pmic-div.c`
Purpose: small PMIC SPMI divider-clock driver. It exposes one or more divider outputs backed by PMIC registers and models the hardware-specific enable/disable timing delays around divider changes.

Important symbols/configuration:
- `struct clkdiv` holds `regmap`, per-divider base offset, spinlock, `clk_hw`, and cached CXO period in ns.
- Hardware registers: `REG_DIV_CTL1` stores a 3-bit encoded divider factor; `REG_EN_CTL` bit 7 enables output.
- `div_factor_to_div()` / `div_to_div_factor()` implement the hardware’s encoded power-of-two divider scheme.
- `__spmi_pmic_clkdiv_set_enable_state()` performs the register write then waits `ndelay()` based on divider and CXO period; disable and enable have different formulas.
- `clk_spmi_pmic_div_set_rate()` disables the clock if currently enabled, updates divider bits, then re-enables with the new factor.

Dependencies/integration:
- Depends on parent-device `regmap`, parent `xo` clock rate, DT properties `reg` and `qcom,num-clkdivs`, and common clock framework registration.
- `spmi_pmic_div_clk_hw_get()` intentionally exposes indices starting at 1, matching DT ABI rather than C array numbering.
- Probe allocates a counted flexible array `struct spmi_pmic_div_clk_cc` and registers one clock per 0x100 stride from the base.

Risks:
- `regmap_read()` return codes are ignored in helper paths like `is_spmi_pmic_clkdiv_enabled()` and `spmi_pmic_clkdiv_set_enable_state()`.
- Divider selection rounds to powers of two only; requested rates may be approximated significantly.
- Clock names are generated into a stack buffer and reused through `init.name`; this relies on `devm_clk_hw_register()` consuming/copying name metadata during registration.

Study notes:
- This file is narrower than the RPM drivers: no SoC tables, just a reusable PMIC primitive.
- The most hardware-specific behavior is the timed enable/disable sequencing based on the parent XO period.

## `sources/bpf-next/drivers/clk/qcom/common.c`
Purpose: shared infrastructure for Qualcomm clock controller drivers. It centralizes regmap mapping, frequency-table lookup helpers, reset/GDSC registration, optional PLL/CBCR preconfiguration, board-clock compatibility shims, and the generic probe path used by SoC-specific CC drivers.

Important symbols/configuration:
- Lookup helpers: `qcom_find_freq()`, `qcom_find_freq_multi()`, `qcom_find_freq_floor()`, `qcom_find_src_index()`, `qcom_find_cfg_index()`.
- `qcom_cc_map()` wraps MMIO resource mapping and regmap creation from a `qcom_cc_desc`.
- `qcom_pll_set_fsm_mode()` programs PLL vote FSM reset/bias/lock fields.
- `_qcom_cc_register_board_clk()` backfills `/clocks/...` entries by registering fixed-rate and optional 1:1 fixed-factor clocks for old DT compatibility.
- `qcom_cc_really_probe()` is the main orchestrator: attach PM domains, optionally runtime-resume RPM-backed blocks, configure PLLs and critical CBCRs, register reset controller, GDSCs, DFS RCGs, `clk_hw`s and `clk_regmap`s, then publish the OF provider and optional interconnect clocks.

Dependencies/integration:
- Pulls in reset, GDSC, regmap-clock, alpha PLL, branch, RCG, and interconnect-clk subsystems.
- Works from `struct qcom_cc_desc` and optional `struct qcom_cc_driver_data`, both defined in `common.h`.
- Many SoC drivers, including the display CC files here, delegate almost all probe work to `qcom_cc_probe()`.

Risks:
- `qcom_cc_clk_hw_get()` returns `NULL` for filtered protected clocks instead of `ERR_PTR(-ENOENT)`, so consumers must tolerate null returns from the provider path.
- Board-clock compatibility code depends on legacy `/clocks` node naming conventions and does silent fallback registration if absent.
- Runtime PM is only balanced via `pm_runtime_put()` on exit from `qcom_cc_really_probe()`; later consumers must manage actual power usage correctly.

Study notes:
- This is the structural hub for the QCOM CC subsystem in this subset.
- The split between `clk_hws` and `clk_regmap` arrays matters: some drivers register pure `clk_hw`s separately from register-backed clocks.

## `sources/bpf-next/drivers/clk/qcom/common.h`
Purpose: public internal header for Qualcomm clock-controller drivers. It defines the descriptor/data structures consumed by `common.c` and exposes helper prototypes used across SoC-specific clock drivers.

Important symbols/configuration:
- PLL FSM bit definitions: `PLL_LOCK_COUNT_SHIFT/MASK`, `PLL_BIAS_COUNT_SHIFT/MASK`, `PLL_VOTE_FSM_ENA`, `PLL_VOTE_FSM_RESET`.
- `struct qcom_icc_hws_data` ties a clock ID to interconnect master/slave IDs.
- `struct qcom_cc_driver_data` describes optional pre-probe PLLs, critical CBCR registers, DFS RCGs, and a custom register-configuration hook.
- `struct qcom_cc_desc` is the central per-driver descriptor: regmap config, register-backed clocks, resets, GDSCs, raw `clk_hw`s, ICC metadata, RPM usage flag, driver-private setup data.
- `struct parent_map` is the source-selector mapping abstraction used by RCG-based drivers.

Dependencies/integration:
- Used by SoC clock drivers and `common.c`; references types from regmap, reset, clock, and GDSC code.
- Declares the helper APIs (`qcom_cc_probe*`, `qcom_find_freq*`, `qcom_pll_set_fsm_mode`, board-clock registration).

Risks:
- This header declares `struct freq_multi_tbl` in prototypes but only forward-declares `struct freq_tbl`; consumers must get the other type from other headers.
- The descriptor is broad and optional-field-heavy; misinitialized counts or arrays would surface only at runtime.

Study notes:
- `qcom_cc_desc` is the contract to understand before reading any SoC-specific CC driver.
- The `use_rpm` flag is notable because it affects probe-time runtime PM behavior in `common.c`.

## `sources/bpf-next/drivers/clk/qcom/dispcc-eliza.c`
Purpose: display clock controller driver for the Eliza platform. It defines PLLs, root clock generators, dividers, branches, resets, and power domains for the display subsystem, then hands registration to the common Qualcomm CC probe path.

Important symbols/configuration:
- DT parent indices enumerate required external inputs such as `BI_TCXO`, `BI_TCXO_AO`, `SLEEP_CLK`, DSI PHY outputs, DP PHY link/VCO clocks, and HDMI PHY PLL clock.
- Three PLLs are defined: `disp_cc_pll0`, `disp_cc_pll1` (Lucid OLE, TCXO parent), and `disp_cc_pll2` (Pongo ELU, sleep-clock parent). Their `alpha_pll_config` blocks are visible hardware programming payloads.
- Many `parent_map` / `clk_parent_data` tables describe mux encoding for different display clock families.
- RCGs cover byte, pixel, DP link/pixel, HDMI, MDP, VSYNC, OSC, sleep, and XO roots; branches expose consumer-facing gates; `clk_regmap_div` instances create interface/link-divider leaves.
- Two GDSCs (`mdss_gdsc`, `mdss_int2_gdsc`), three resets, and critical CBCR registers are bundled into `disp_cc_eliza_desc`.
- `clk_eliza_regs_configure()` sets `BIT(4)` in `DISP_CC_MISC_CMD` to enable MDP clock gating.

Dependencies/integration:
- Depends on `common.h` probe helpers, alpha PLL/RCG/branch/divider implementations, reset/GDSC infrastructure, and DT binding `qcom,eliza-dispcc.h`.
- Sets `.use_rpm = true`, so common probe will runtime-resume the device during registration.
- The large `disp_cc_eliza_clocks[]` array is the DT ABI mapping from binding IDs to actual clocks.

Risks:
- The visible MDP frequency table repeats the same parent/divider tuple for many distinct output rates; correctness depends on downstream clock ops or hidden PLL programming assumptions not shown here.
- Several parents are represented by the same PLL hw with different symbolic names (`OUT_MAIN`, `OUT_EVEN`), so mux semantics rely on parent-map encoding rather than distinct hw objects.
- Register coverage comment notes some addresses beyond `max_register` belong to TrustZone; accidental expansion could cross secure boundaries.

Study notes:
- This file is mostly declarative hardware topology plus one tiny register quirk hook.
- Read it together with `common.c`: the SoC file defines topology/data; the common layer performs nearly all registration and power-management plumbing.

## `sources/bpf-next/drivers/clk/qcom/dispcc-glymur.c`
Purpose: display clock controller driver for Glymur. It is structurally similar to Eliza but targets a newer block layout with different PLL type/configuration, extra standalone PHY parents, DPIN divider clocks, and a somewhat different exported clock set.

Important symbols/configuration:
- External parent enums include standalone PHY PLL link/VCO-div clocks in addition to DP/DSI inputs and sleep/TCXO.
- Two Taycan EKO T PLLs are defined: `disp_cc_pll0` (~257.142858 MHz config) and `disp_cc_pll1` (600 MHz config).
- Parent maps expand DP pixel and link selection to cover standalone PHY resources.
- Several RCGs set `.hw_clk_ctrl = true` (`disp_cc_mdss_ahb_clk_src`, `disp_cc_mdss_mdp_clk_src`), indicating hardware-controlled gating/handshake semantics.
- New divider/branch pairs such as `disp_cc_mdss_dptx[0-3]_link_dpin_div_clk_src` and corresponding `..._link_dpin_clk` expose additional DPIN interface clocks.
- Two GDSCs, three resets, critical CBCRs, regmap config, PLL list, and `disp_cc_glymur_desc` drive registration via `qcom_cc_probe()`.

Dependencies/integration:
- Same core infrastructure as Eliza: common probe path, PLL/RCG/branch/divider/GDSC/reset helpers, and DT binding `qcom,glymur-dispcc.h`.
- `.use_rpm = true` again routes probe through runtime PM handling in `common.c`.
- The `disp_cc_glymur_clocks[]` table is the binding-to-clock ABI surface.

Risks:
- Some RCGs have no explicit `freq_tbl` even though they use mux/divider-style ops; rate behavior then depends entirely on generic ops and parent programming visible elsewhere.
- The file is large and index-driven; any mismatch between binding IDs and `disp_cc_glymur_clocks[]` order would silently break ABI.
- `max_register = 0x11014` is substantially larger than Eliza’s space, so accidental off-by-one register definitions could be harder to spot.

Study notes:
- Compared with Eliza, the most visible architectural differences are the Taycan PLL type, extra standalone PHY parents, and the DP link-DPIN clock branches.
- This is another good example of the QCOM pattern: almost all hardware description is static C data, with probe reduced to a single `qcom_cc_probe()` call.
