# Research: sources/bpf-next/drivers/clk/qcom/camcc-qcs615.c

Source group: `group-001119-78e12335f2cc`
Grouped report: `Docs/researches/groups/group-001119-78e12335f2cc_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-qcs615.c`
- Purpose: static clock-controller description for the QCS615 camera complex, covering imaging pipeline blocks such as BPS, IFE, IPE, JPEG, LRME, CSI PHY timers, and sensor master clocks.
- Important symbols/configuration: four PLLs are defined, with `cam_cc_pll2_out_aux2` as the only explicit post-divider output. Parent maps select among PLL aux/early/main outputs; `ftbl_*` tables describe the supported operating points for each RCG source; `cam_cc_qcs615_clocks[]`, `cam_cc_qcs615_gdscs[]`, and `cam_cc_qcs615_resets[]` provide the exported ABI-facing inventory.
- Dependencies: bound to `dt-bindings/clock/qcom,qcs615-camcc.h`; uses standard Qualcomm clock building blocks (`clk_alpha_pll`, `clk_rcg2`, `clk_branch`, `gdsc`, reset map). Registration again goes through the generic `qcom_cc_probe()`.
- Integration role: the descriptor wires together one top GDSC plus per-engine child GDSCs (`bps`, `ife_0`, `ife_1`, `ipe_0`), making this file the SoC-specific data source for the common clock framework rather than a custom driver implementation.
- Risks: there is no explicit variant logic or manual keepalive clock programming here, so correctness depends entirely on the static register offsets and on consumers enabling the right clocks. The large reused frequency tables and sparse parent selector encodings are the main maintenance hazard.
- Study notes: compared with Milos, this file is smaller and more “classic” Titan-camera style. Compared with SC7180, it is very similar structurally but uses DT index-based parent data instead of firmware-name parents and does not export a separate non-regmap clock HW.
