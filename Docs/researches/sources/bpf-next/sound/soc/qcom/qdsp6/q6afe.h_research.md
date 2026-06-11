# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6afe.h

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6afe.h`
- Purpose: public AFE API/header for other Qualcomm audio drivers.
- Important symbols/config: clock ID namespace (`Q6AFE_LPASS_CLK_ID_*`), clock attribute constants, per-interface config structs (`q6afe_hdmi_cfg`, `q6afe_slim_cfg`, `q6afe_i2s_cfg`, `q6afe_tdm_cfg`, `q6afe_cdc_dma_cfg`, `q6afe_usb_cfg`), and exported helpers such as `q6afe_port_get_from_id()`, `q6afe_port_set_sysclk()`, and LPASS vote functions.
- Dependencies: `../common.h` for LPASS port enums and shared kernel/ALSA types.
- Integration role: stable interface boundary between machine/DAI drivers and the AFE transport implementation in `q6afe.c`.
- Risks: public `struct q6afe_usb_cfg` exposes only sample-rate/bit-width/channel count, but `q6afe.c` internally expects more USB fields (`endian`, `service_interval`); duplicated clock/channel constants overlap with other qdsp6 headers, so divergence would be hard to detect.
- Study notes: this header defines the caller-visible contract; when studying AFE users, check which of these config structs they fill before calling `*_prepare()`.
