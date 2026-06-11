# Research: sources/bpf-next/drivers/clk/qcom/kpss-xcc.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/kpss-xcc.c`
- Purpose: small driver exposing a KPSS auxiliary mux clock for Krait-era systems.
- Important symbols: `aux_parents[]` names the two possible parents (`pll8_vote`, `pxo_board`), `aux_parent_map[]` maps them to raw mux values, and `kpss_xcc_driver_probe()` chooses register offset and output name based on compatible/match data.
- Dependencies: plain clk-provider APIs only; uses `devm_clk_hw_register_mux_parent_data_table()` rather than the QCOM CC framework.
- Integration role: for `qcom,kpss-acc-v1`, the output name comes from `clock-output-names` and register base is offset by `0x14`; for `qcom,kpss-gcc`, it hardcodes `acpu_l2_aux` and uses offset `0x28`. It then registers an OF clock provider returning that mux.
- Risks: pointer-valued match `.data = (void *)1UL` is only a Boolean selector; the driver never removes the OF provider explicitly because it uses non-devm `of_clk_add_hw_provider()`, so lifetime assumptions rely on platform-driver/device teardown semantics.
- Study notes: this is a narrowly scoped mux-only driver and a useful precursor to the more elaborate Krait clock composition in `krait-cc.c`.
