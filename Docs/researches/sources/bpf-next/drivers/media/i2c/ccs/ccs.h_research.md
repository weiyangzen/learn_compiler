# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs.h

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs.h`
- Shared internal header that ties the whole driver together: core constants, helper macros, subdevice layout, hardware config, module-ident tables, and the main `struct ccs_sensor`.
- Important structures: `ccs_hwconfig` captures bus/clock/address/strobe settings from firmware node data; `ccs_module_ident` and `ccs_module_info` describe detected hardware and quirk selection; `ccs_subdev` wraps each V4L2 entity; `ccs_sensor` is the full device state.
- Key macros: `CCS_LIM()` / `CCS_LIM_AT()` access cached capability values; `to_ccs_subdev()` / `to_ccs_sensor()` handle container conversion; `CCS_IDENT_*` helpers build the supported-module table.
- Dependencies: includes all other local CCS headers plus `../ccs-pll.h` and `smiapp-reg-defs.h`; nearly every compilation unit in this subset includes it.
- Integration role: the fields in `struct ccs_sensor` explain the core architecture: cached limits, parsed firmware, PLL state, V4L2 controls, media subdevices, and runtime PM/streaming state are all centralized here.
- Risks/study notes: `streaming` is an `u8` but stream APIs accept a `u64 streams_mask`, so the implementation is only comfortably safe for the current single-stream model; `CCS_SUBDEVS` is fixed at 3, matching the current `src` + optional `scaler` + `binner` + `pixel_array` arrangement only because `src` lives in `ssds[0]` and one pipeline stage is optional.
