# Research: sources/bpf-next/drivers/media/platform/microchip/microchip-isc.h

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/microchip/microchip-isc.h`
Primary shared header for ISC/XISC internals. It defines device-private structures (`isc_device`, `isc_clk`, `isc_buffer`, `isc_subdev_entity`, `isc_format`, `fmt_config`, `isc_ctrls`, `isc_reg_offsets`), pipeline bit definitions, pad enums, gamma/control constants, and prototypes for exported shared helpers. Integration role: it is the binding contract between the common core, the clock/scaler helpers, and the SoC-specific drivers. Important design points are the function-pointer hook block (`config_*`, `adapt_pipeline`), the grouped substructures for media pads/scaler state, and AWB/histogram state embedded in `isc_ctrls`. Risks/study notes: the include guard appears incomplete in the visible snippet (`#ifndef _MICROCHIP_ISC_H_` without a matching `#define` nearby), which may be a transcription issue or a real bug worth checking in-tree; also, this header encodes many layout assumptions, so ABI stability between common and product objects depends on it exactly matching all users.
