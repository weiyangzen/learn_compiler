# Research: sources/bpf-next/sound/soc/qcom/lpass-ipq806x.c

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/lpass-ipq806x.c`
- Purpose: SoC-specific LPASS CPU DAI driver for IPQ806x, split from the generic LPASS CPU code.
- Important symbols: `ipq806x_lpass_cpu_dai_driver` exposes one playback-only MI2S DAI; `ipq806x_data` fills `struct lpass_variant` with register bases/strides and field layouts; platform driver binds `"qcom,lpass-cpu"`.
- Clock/config flow: `ipq806x_lpass_init()` gets `ahbix-clk`, sets it to `LPASS_AHBIX_CLOCK_FREQUENCY`, then enables it; `exit()` disables it.
- DMA policy: `ipq806x_lpass_alloc_dma_channel()` always returns `IPQ806X_LPAIF_RDMA_CHAN_MI2S` for playback and rejects capture with `-EINVAL`; `free_dma_channel()` is a no-op.
- Dependencies: ALSA SoC core, clk framework, OF platform matching, generic LPASS hooks from `lpass.h` and register helpers from `lpass-lpaif-reg.h`.
- Integration role: plugs one concrete hardware layout into generic `asoc_qcom_lpass_cpu_platform_probe/remove`.
- Risks/study notes: capture is explicitly unimplemented even though WRDMA fields exist in the variant; only one DAI is exposed, so multi-port capability in the register map is not used here.
