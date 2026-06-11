# Research: sources/bpf-next/sound/soc/intel/keembay/kmb_platform.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/intel/keembay/kmb_platform.c`
Purpose: Intel KeemBay I2S/TDM/HDMI ASoC platform/CPU-DAI driver, supporting both PIO and DMA transfer modes.

Important symbols/configuration: `kmb_pcm_hardware`; PIO data movers `kmb_pcm_tx_fn()`, `kmb_pcm_rx_fn()`, and HDMI-specific `hdmi_reformat_iec958()`; DAI ops such as `kmb_set_dai_fmt()`, `kmb_dai_hw_params()`, `kmb_dai_trigger()`; platform probe `kmb_plat_dai_probe()`. Three DAI descriptors are exposed via OF match data: `intel_kmb_i2s_dai`, `intel_kmb_hdmi_dai`, `intel_kmb_tdm_dai`.

Dependencies/integration: relies on register definitions/driver state in `kmb_platform.h`, Linux clock, DMAengine, IRQ, OF matching, and ASoC component/DAI APIs. The probe selects PIO if no `dmas` property exists, otherwise it registers generic DMAengine PCM and only the CPU DAI component.

Risks/study notes: master/slave clocking rules are strict and asymmetric: multichannel audio rejects clock-provider mode, while 2-channel mode requires it. IRQ/PIO paths update `tx_ptr`/`rx_ptr` via `cmpxchg`, but there is still subtle concurrency between ISR and ALSA control flow. HDMI IEC958 handling rewrites the user buffer in place before transmission.
