# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6afe-clocks.c

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6afe-clocks.c`
- Purpose: LPASS/Q6AFE clock provider registration table for DSP-controlled audio clocks and hardware vote clocks.
- Important symbols: `Q6AFE_CLK` macro populates `struct q6dsp_clk_init`; `q6afe_clks[]` lists MI2S, PCM, TDM, MCLK, codec-core, and vote clocks; `q6dsp_clk_q6afe` provides the descriptor and DSP callback hooks.
- Dependencies: `q6dsp-lpass-clocks.h` generic clock framework, `q6afe.h` DSP clock control functions, DT binding `qcom,q6afe.h`.
- Integration role: binds `"qcom,q6afe-clocks"` to `q6dsp_clock_dev_probe`, giving the kernel a logical clock provider backed by Q6AFE DSP commands.
- Risks/study notes: most clocks default to a hard-coded `19200000` rate in the table; vote clocks are represented differently via `Q6DSP_VOTE_CLK`, so consumers need to know whether they are setting a frequency or a hardware block vote.
