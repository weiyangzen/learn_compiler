# Research: sources/bpf-next/sound/soc/xilinx/xlnx_i2s.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/xilinx/xlnx_i2s.c`
- Purpose: CPU DAI driver for Xilinx I2S transmitter/receiver soft IP, including dynamic DAI description from DT properties and optional sysclk-based sample-rate constraints.
- Important symbols: `struct xlnx_i2s_drv_data` embeds a per-device `snd_soc_dai_driver`; `xlnx_i2s_set_sysclk()` populates a ratnum constraint based on sample width/channels; `xlnx_i2s_hw_params()` computes and programs SCLK divisor and per-channel enable registers; `xlnx_i2s_trigger()` toggles the core enable bit.
- Dependencies/integration: uses DT properties `xlnx,num-channels` and `xlnx,dwidth`, and distinct compatibles for tx vs rx. Meant to connect to the formatter or another platform DMA layer.
- Risks: no `.remove` handler, so teardown is fully devm-based; only 16- and 24-bit PCM formats are accepted; channel count from DT is doubled (`* 2`), so the property encodes stereo pairs rather than total channels.
- Study notes: the rate constraint path is important: if sysclk is set, runtime rates are restricted to divisors representable by 8-bit `I2STIM`.
