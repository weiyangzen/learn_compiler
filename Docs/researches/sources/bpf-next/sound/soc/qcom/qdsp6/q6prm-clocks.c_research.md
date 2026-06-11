# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6prm-clocks.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6prm-clocks.c`
- Purpose: registers LPASS clock resources exposed through the Q6 PRM service as a Linux platform clock driver.
- Key symbols: `Q6PRM_CLK()` fills `struct q6dsp_clk_init`; `q6prm_clks[]` enumerates many LPASS MI2S/MCLK IDs plus `Q6DSP_VOTE_CLK(...)` entries for hardware-core votes; `q6dsp_clk_q6prm` binds the list to PRM callbacks.
- Integration: OF match `"qcom,q6prm-lpass-clocks"` passes `q6dsp_clk_q6prm` via `.data`; probe is delegated to shared `q6dsp_clock_dev_probe`.
- Dependencies: dt-bindings for LPASS port IDs, shared `q6dsp-lpass-clocks.h`, PRM control functions from `q6prm.c`.
- Risks / notes: all fixed-rate entries default to `19200000`; correctness depends on downstream users overriding/setting rates through PRM rather than assuming that constant is physically programmed.
