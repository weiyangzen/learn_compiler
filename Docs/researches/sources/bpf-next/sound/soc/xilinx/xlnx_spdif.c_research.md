# Research: sources/bpf-next/sound/soc/xilinx/xlnx_spdif.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/xilinx/xlnx_spdif.c`
- Purpose: Xilinx SPDIF CPU DAI driver for playback or capture, including soft reset, clock divider programming, RX stream detection via channel-status IRQ, and basic trigger control.
- Important symbols: `struct spdif_dev_data` holds mode, audio clock, channel-status waitqueue, and MMIO/clock state; `xlnx_spdif_hw_params()` maps derived divider values to encoded hardware settings; `rx_stream_detect()` waits up to 40 ms for channel-status update before allowing capture start; probe selects tx vs rx DAI based on `xlnx,spdif-mode`.
- Dependencies/integration: DT properties `xlnx,spdif-mode` and `xlnx,aud_clk_i`; receiver path requires an IRQ and uses a waitqueue for stream presence gating.
- Risks: startup enables global IRQs for capture but shutdown just resets the core; divider support is discrete, so unsupported clock/rate combinations fail even if mathematically close.
- Study notes: this driver exposes raw PCM capabilities, but receive readiness depends on AES channel-status traffic, not just DMA/clock availability.
