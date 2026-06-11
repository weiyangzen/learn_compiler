# Research: sources/bpf-next/drivers/clk/imx/clk-imx6q.c

Source group: `group-001103-3f158d7378c1`
Grouped report: `Docs/researches/groups/group-001103-3f158d7378c1_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx6q.c`
- Purpose: full CCM/anatop clock implementation for the i.MX6Q/i.MX6DL/i.MX6QP family, including PLLs, PFDs, muxes, dividers, shared gates, DT clock-provider registration, and default runtime parent/rate policy.
- Important symbols/config: large parent tables (`periph_pre_sels[]`, `ldb_di_sels[]`, `ipu*_sels[]`, `cko*_sels[]`); `hws`/`clk_hw_data`; divider tables for ENET/post/video; SoC detection helpers `clk_on_imx6q()`, `clk_on_imx6qp()`, `clk_on_imx6dl()`; DT parsers `of_assigned_ldb_sels()` and `pll6_bypassed()`; LDB glitch-avoidance helpers `mmdc_ch1_disable()`, `mmdc_ch1_reenable()`, `init_ldb_clks()`; `disable_anatop_clocks()`.
- Dependencies: common clock `clk_hw` API, OF parsing, `imx6q-iomuxc-gpr` syscon bits, SoC revision APIs, DT bindings `imx6qdl-clock.h`, local IMX clock helpers including busy mux/divider, fixup mux/divider, LDB-special muxes, shared gate refcounting, and MMDC handshake masking.
- Integration role: this is the central clock topology for several i.MX6 variants. It exports a onecell provider, registers named aliases like `"enet_ref"`, and programs board-facing defaults for IPU/LDB, PCIe/LVDS, ENFC, CLKO, GPU, SPDIF, and USB PHY gate state.
- Risks: variant branching is dense and behavior changes materially across Q/DL/QP; LDB source switching must follow the exact workaround sequence or hardware can glitch/lock; ENET PLL bypass is treated as quasi-static because the framework cannot model all coupled outputs; many boot-time `clk_set_parent()`/`clk_set_rate()` calls ignore return codes.
- Study notes: trace from anatop PLLs/PFDs to CCM mux/divider layers, then to CCGR gates. The DT-assigned-clock parsing is important because some parents are fixed up before the clocks are even registered.
