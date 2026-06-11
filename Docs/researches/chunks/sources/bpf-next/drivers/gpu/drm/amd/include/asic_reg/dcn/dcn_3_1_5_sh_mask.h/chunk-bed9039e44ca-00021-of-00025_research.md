## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register shift/mask header. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by AMDGPU display code to read, compose, and update MMIO register fields safely.

Important visible register groups:

- HPO DisplayPort stream/audio/metadata blocks:
  - `DP_STREAM_ENC3_*`: stream encoder clock gating, pixel/audio mux selection, FIFO status/control.
  - `APG3_*`: audio packet generator reset, enable, debug generation, audio CRC, status, memory power.
  - `DME9_*`: metadata engine requestor, enable, double-buffer state, missed-transmission status.
  - `VPG9_*`: video packet generator generic packet data, frame/immediate update controls, ISRC/MPEG info, memory power.
  - `DP_SYM32_ENC3_*`: symbol encoder enable/reset, video FIFO, MSA data, GSP sideband packet controls, SDP/audio controls, metadata packet control, stream enable/status, CRC, memory power.
- HPO DisplayPort link/PHY blocks:
  - `DP_LINK_ENC0_*`, `DP_LINK_ENC1_*`: link encoder clocks and spare registers.
  - `DP_DPHY_SYM320_*`, `DP_DPHY_SYM321_*`: DPHY enable/reset, mode/lane count, virtual-channel rate controls, SAT VC slot/encryption fields, test-pattern configuration, PRBS seeds, custom symbols, error status, symbol override, CRC controls/status.
- Display host VM and HDA audio:
  - `DCHVM_*`: host VM init, clock gating, memory power, RIOMMU prefetch/status fields.
  - `CORB_*`, `RIRB_*`, `IMMEDIATE_*`, `DMA_POSITION_*`: HDA controller command/response ring and immediate command fields.
  - `AZSTREAM0_*` through `AZSTREAM7_*`: repeated HDA output stream descriptor control/status, buffer position, cyclic length, format, BDL pointer fields.
- Legacy/debug indexed blocks:
  - VGA sequencer/CRTC/graphics/attribute register fields: `SEQ*`, `CRT*`, `GRA*`, `ATTR*`.
  - Debug/perf fields: `PERFMON_DEBUG*`, `VGADCC_DBG_*`, `IDDCCIF*`, `MCIF_WB_DEBUG*`, `DPG*_DPG_DEBUG*`, `FMT0_FMT_DEBUG*`.

Dependencies are implicit: this header provides constants consumed by AMD display driver register access macros/functions elsewhere. It contains no functions, types, includes, or executable logic in this chunk. The ABI-relevant aspect is the exact mapping of symbolic field names to hardware bit positions and masks.

Integration role: these definitions let higher-level DCN code manipulate hardware registers without hard-coding shifts and masks at each call site. The repeated numbered blocks (`ENC3`, `SYM320/321`, `AZSTREAM0-7`) indicate per-instance hardware register layouts with mostly identical field structure but distinct symbol prefixes.

Risks and gotchas:

- This chunk starts mid-token (`ine DP_SYM32...`), so the first visible line is incomplete and should not be treated as a valid definition in isolation.
- Masks must match shifts exactly; any hand edit can silently corrupt MMIO programming.
- Many fields are status/clear/pending bits (`*_CLR`, `*_PENDING`, `*_DONE`, `*_STATUS`); read/write semantics are hardware-defined and cannot be inferred from the mask alone.
- Several blocks are highly repetitive. Copy/paste or generated-header drift between instances such as `DP_DPHY_SYM320` and `DP_DPHY_SYM321` would be hard to spot manually.
- Some values use narrow masks such as `0x00FFL` beside 32-bit masks such as `0xFFFFFFFFL`; callers must preserve register width expectations.

Study notes: read these names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The address-block comments are the best local map of subsystem boundaries. For compiler or tooling study, this file is a large macro namespace stress case: generated identifiers are long, repetitive, and encode hardware structure directly in symbol names.
