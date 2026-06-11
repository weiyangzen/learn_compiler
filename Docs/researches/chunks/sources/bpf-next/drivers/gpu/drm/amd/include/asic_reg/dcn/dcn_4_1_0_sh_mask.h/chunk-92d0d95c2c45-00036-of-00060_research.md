## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD DCN 4.1.0 display hardware, specifically around `DPCSSYS_CR1` PHY/DIG/ANA control blocks. It contains only preprocessor constants: each register field has a `__SHIFT` macro and matching `_MASK` macro, used by driver code to pack, extract, or update memory-mapped hardware register fields.

Important symbol families visible here:

- `DPCSSYS_CR1_SUP_DIG_*`: shared/supervisor digital and analog controls, including RTUNE status/configuration, MPLLA/MPLLB override outputs, bandgap/reference voltage controls, PMIX controls, and analog status.
- `DPCSSYS_CR1_LANE0_*`: lane 0 TX-oriented control/status definitions, including ASIC override input/output, ASIC-facing input/output, TX power states, TX power-up timing, DCC DAC control, TX clock alignment, LBERT, RX statistics, and analog TX override/status fields.
- `DPCSSYS_CR1_LANE1_*`: lane 1 definitions, extending beyond TX into RX controls: RX ASIC overrides, RX equalization, RX power states/timing, VCO calibration, CDR/DPLL controls, adaptation control/status, slicer/DFE offsets, and LBERT.
- Repeated patterns such as `*_OVRD_EN`, `*_OVRD_IN`, `*_OVRD_OUT`, `*_ASIC_IN`, and `*_ASIC_OUT` distinguish forced software override fields from hardware-observed or hardware-driven signal mirrors.
- Most fields are 16-bit register slices, with masks ending in `L` and explicit reserved fields such as `RESERVED_15_10_MASK`.

Dependencies are implicit: this header depends on C preprocessor use and on surrounding AMDGPU/DC register access helpers elsewhere that consume `*_SHIFT` and `*_MASK` constants. No functions, types, includes, or executable logic are visible in this chunk.

Integration role: this file is ABI/binary-tooling-relevant because these constants encode the hardware register layout. Driver register writes for link PHY bring-up, lane power sequencing, TX/RX calibration, DPLL/CDR tuning, DisplayPort/HDMI lane behavior, diagnostics, and test modes likely depend on exact bit positions. The lane-indexed duplication suggests higher-level code may use macro expansion or register tables to select lane-specific fields.

Risks and maintenance notes:

- Any incorrect mask/shift value can silently program the wrong hardware bit, causing display link failures, unstable PHY calibration, or difficult-to-debug power sequencing issues.
- Reserved masks are documented but not behaviorally protected here; callers must avoid modifying reserved bits unless the register write helper preserves them.
- Lane 0 and lane 1 blocks are similar but not identical in this chunk: lane 1 includes RX power, VCO, CDR, DPLL, and adaptation controls visible here, while lane 0 coverage shown is more TX/stat/analog focused. Do not assume lane symmetry from names alone.
- Some field names appear typo-prone or generated, e.g. `SHIFT_MASTER_LANE_ORVD_EN`; consumers must match generated names exactly.
- Multi-part values are split across registers, such as `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, or `TX_ANA_CTRL_LEG_PULL_EN_13_0` plus `_19_14`; callers need coordinated packing across registers.

Study notes: read this as a generated hardware contract, not hand-written logic. Group macros by register comment, then pair each `__SHIFT` with its `_MASK`. Focus on override-enable fields before forced value fields, power-state registers before timing registers, and status registers before calibration/debug counters.
