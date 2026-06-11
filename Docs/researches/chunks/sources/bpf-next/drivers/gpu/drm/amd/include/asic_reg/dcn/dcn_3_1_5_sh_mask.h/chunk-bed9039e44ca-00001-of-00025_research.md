## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

Partial view of an AMDGPU DCN 3.1.5 register bitfield header. It contains only C preprocessor definitions: `*_SHIFT` and `*_MASK` constants for MMIO register fields. No functions, structs, includes, or runtime logic are visible. The chunk starts with an MIT-style AMD copyright/license block and an include guard `_dcn_3_1_5_SH_MASK_HEADER`; the closing `#endif` is not visible in this chunk.

Important symbol pattern: each field is named as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible address-block comments group definitions for display clock/control hardware, including DCCG clock generation, DC perfmon blocks, DMCU, DMCUB/RBBMIF security/status, and interrupt routing.

Major visible register groups:
- `DENTIST_DISPCLK_CNTL`, `DISPCLK_FREQ_CHANGE_CNTL`, `DPPCLK_DTO_CTRL`, `DSCCLK_DTO_CTRL`: display/DPP/DSC clock divider, ramping, DTO, and change-status fields.
- `PHYPLL[A-E]_PIXCLK_RESYNC_CNTL`, `OTG[0-3]_PIXEL_RATE_CNTL`, `DP_DTO*`, `DTBCLK_DTO*`: pixel clock, DisplayPort DTO, DTB clock, and OTG pixel-rate selection fields.
- `DCCG_GATE_DISABLE_CNTL*`, `*_CGTT_BLK_CTRL_REG`, `FORCE_SYMCLK_DISABLE`: clock gating controls and delays.
- `DCCG_PERFMON_CNTL*`, `DC_PERFMON0_*`, `DC_PERFMON1_*`, and beginning of `DC_PERFMON2_*`: performance counter configuration, state, interrupt, high/low counter value fields.
- `DMCU_*`: display microcontroller reset/status, firmware address/checksum, ERAM/IRAM host access, interrupt routing, scratch, mailbox-style master/slave communication registers, and perfmon/DPRX interrupt routing.
- `DMCUB_RBBMIF_SEC_CNTL`, `RBBMIF_*`: security level/trust/source fields and RBBM interface timeout/status controls.

Dependencies are purely preprocessor-level in this visible chunk. Other files must provide the actual register address definitions and register access helpers; this header only provides bit positions and masks used to compose/read hardware register values.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code depends on these constants matching the DCN 3.1.5 hardware register layout exactly; wrong masks or shifts would write incorrect MMIO bits, affecting clocks, interrupts, firmware communication, power gating, or perf counters.

Risks and gotchas:
- Several high-bit masks use `L` constants, including `0x80000000L`; consumers should avoid signedness surprises when storing in narrower or signed types.
- Some fields intentionally share the same bit for status and clear semantics, e.g. `*_INT_OCCURRED` and `*_INT_CLEAR`, or perfmon interrupt status/ack pairs. Reads and writes may have different hardware meanings.
- Names like `*_MASK_MASK` are generated from fields ending in `_MASK`; they are awkward but intentional.
- Repeated per-instance blocks are very similar but not always identical; copying between `OTG`, `DMCU`, or perfmon instances can silently target the wrong bit.
- The chunk ends mid-definition at `DC_PERFMON2_PERFCOUNTER_STATE__PERFCO`, so later fields and the guard closure are unavailable here.

Study notes: read this as generated register metadata, not handwritten driver logic. Start by following the `addressBlock` comments, then map each register to its `SHIFT`/`MASK` pair. For any write path, check whether the field is enable/status/ack/clear, because the same bit position may represent different operations depending on access direction.
