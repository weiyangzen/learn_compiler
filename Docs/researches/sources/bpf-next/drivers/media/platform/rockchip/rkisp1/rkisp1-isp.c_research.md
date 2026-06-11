# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-isp.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-isp.c`
Purpose: implements the `rkisp1` ISP subdevice and virtual routing logic: gasket control on i.MX8MP, CIF/ISP path configuration, crop/format state, stream on/off, frame-sync events, and ISP IRQ handling. Important symbols are `rkisp1_config_{isp,path,ism,cif}()`, `rkisp1_isp_{start,stop,s_stream}`, the sink/source crop/format setters, and `rkisp1_isp_isr()`/`rkisp1_isp_sof()`.

Dependencies/integration: consumes `rkisp1-common` format metadata, coordinates with params/stats capture, calls into the upstream source subdev (sensor or CSI), and drives downstream resizer/capture expectations through source-pad state. Risks/study notes: sink/source media-bus codes are constrained by pixel-encoding rules, crop alignment is enforced to even widths/left offsets, Bayer-to-YUV conversion affects quantization defaults and params setup, and IRQ ordering matters because `FRAME` and `V_START` can co-occur and are explicitly de-skewed.
