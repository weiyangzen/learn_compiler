# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-clocks.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-clocks.c`
- Purpose: common-clock-framework provider that exposes DSP-controlled LPASS clocks or LPASS hardware votes as Linux clocks.
- Important symbols/config: `struct q6dsp_clk`, `struct q6dsp_cc`, `clk_q6dsp_prepare()/unprepare()`, `clk_vote_q6dsp_block()/clk_unvote_q6dsp_block()`, `q6dsp_of_clk_hw_get()`, and `q6dsp_clock_dev_probe()`. Clocks with `rate != 0` use set/unset semantics; clocks with `rate == 0` use vote/unvote semantics.
- Dependencies: CCF APIs, DT clock provider APIs, and callback descriptors from `q6dsp-lpass-clocks.h`.
- Integration role: adapts SoC-specific LPASS clock operations provided by a descriptor into a generic OF clock provider consumable by other drivers.
- Risks: `q6dsp_of_clk_hw_get()` mutates `clk->attributes` on a shared `q6dsp_clk` object each time a phandle is resolved, so multiple consumers requesting the same clock ID with different attributes can interfere; rate changes are cached locally and only applied on `prepare()`.
- Study notes: this file is intentionally generic; the real DSP operations come from the matched `q6dsp_clk_desc`.
