## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial header chunk defining bitfield `__SHIFT`/`__MASK` macros for DCN 3.2.0 PHY/register programming. This slice is entirely preprocessor data: no functions or types, just register-field metadata that C code can combine with register address headers and MMIO helpers elsewhere. The content looks machine-generated and acts as a hardware contract layer.

Purpose and visible scope:
- `C20_PHY_CR2_LANE3_DIG_RX_STAT_*` covers lane-3 RX statistics, sample counters, pattern-match controls, calibration clocks, IQC controls, analog RX override/status, slicer/scope/IQ settings, DAC/AFE trim, loopback, termination, and analog CREG registers.
- `C20_PHY_CR2_RAWLANE0_DIG_TX_*` and `...DIG_RX_*` cover raw lane 0 PCS/FW/PMA crossbar overrides, context config, IRQ control, lane FSM control, term code, off-channel status, margining, adaptation, and calibration control/status.
- `C20_PHY_CR2_RAWLANE0_DIG_FSM_*` exposes firmware/FSM jump, breakpoint, scratch, lock, fast-path, and many “skip calibration” feature toggles.
- The chunk ends by starting the same pattern for `RAWLANE1`, confirming strong lane-wise repetition.

Important symbols/configuration patterns:
- Every field is split into paired macros like `FOO__BAR__SHIFT` and `FOO__BAR_MASK`; consumers are expected to pack/unpack bits manually.
- Common control idioms appear repeatedly: `*_OVRD_EN`, `*_SELF_CLEAR_DISABLE`, `*_DONE`, `*_IRQ`, `*_IRQ_CLR`, `*_STATUS`, `*_CFG_*`, and `RESERVED_*`.
- RX adaptation/margining is prominent in raw-lane RX blocks: `ADAPT_REQ`, `ADAPT_MODE`, `ADAPT_SEL`, `MARGIN_IQ`, `MARGIN_VDAC`, `RX_MARGIN_*`, `PHSADJ_*`, and FOM/error registers.
- FSM tuning is heavily parameterized via many single-bit `SKIP_*` macros, suggesting firmware/microsequencer-controlled calibration stages can be selectively bypassed.

Dependencies and integration role:
- This header depends conceptually on companion register-offset headers and register read/modify/write helpers, but none are shown here.
- Integration is low-level and ABI-sensitive: driver code uses these masks/shifts to compose exact register values for the PHY, PCS/PMA bridges, IRQ handling, adaptation, and bring-up/calibration sequences.
- Because names encode hardware hierarchy (`C20_PHY_CR2` -> lane/rawlane -> digital/analog block -> register -> field), the header is also a map for tracing firmware or driver register programming paths.

Risks:
- Reserved-bit fields are pervasive; incorrect writes could stomp undocumented behavior if callers fail to preserve masked bits.
- The repeated lane/block naming is error-prone; it is easy to mix `LANE3` with `RAWLANE0`, or TX vs RX variants, since symbols differ only by a few tokens.
- Self-clearing and done/acknowledge semantics (`*_CLR`, `*_DONE`, `*_ACK`, `*_SELF_CLEAR_DISABLE`) imply ordering/timing sensitivity not documented in this chunk.
- Since this is macro-only metadata, compile-time type safety is minimal; misuse will compile cleanly.

Study notes:
- Read these registers by family, not alphabetically: RX stat/IQC/analog lane controls, then raw-lane TX, raw-lane RX, then FSM.
- The most useful mental model is “address header chooses the register; this header chooses the bits.”
- For reverse-mapping driver behavior, search for exact register stem names like `DIG_RX_PCS_XF_CNTX_CFG_` or `DIG_FSM_SKIP_RX_` in the corresponding driver sources.
- The repeated `SHIFT`/`MASK` pairs make this header suitable for automated extraction if you need a register database or bitfield decoder.
