## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

**Purpose:** Partial generated-style AMD DPCS 3.1.4 register bitfield header. This chunk defines `*_SHIFT` and `*_MASK` preprocessor constants for 16-bit Display PHY / DPCS control and status registers, mostly under `DPCSSYS_CR1_*`.

**Important symbols/configuration:** The visible chunk covers lane-scoped and raw/common PHY register fields:
- `DPCSSYS_CR1_LANE2_*`: analog TX/RX override, termination, EQ, RX calibration/DAC/AFE/scope/slicer/IQ, status, signal detect, DCC, and reserved analog register masks.
- `DPCSSYS_CR1_LANE3_*`: ASIC lane/TX/RX override inputs/outputs, lane ASIC in/out signals, TX power state registers `P0`, `P0S`, `P1`, `P2`, TX power-up timing, DCC DAC controls, TX clock alignment, LBERT, RX statistics/match/stat counters, and analog TX override/status/DCC fields.
- `DPCSSYS_CR1_RAWCMN_*`: common PHY reset/control, MPLLA/MPLLB override and bandwidth/SSC/fractional controls, common PLL state, SRAM boot/load config, power-gate override, support analog override, firmware ID, RTUNE values, reference range, and common misc timing.
- `DPCSSYS_CR1_RAWLANE0_*`: PCS/PMA cross-interface TX/RX override and status fields, RX adaptation/equalization controls, FSM override/status/fast-mode flags, IRQ status/clear/mask fields, and PMA lane/supervisor/TX/RX override fields.

**Dependencies:** This chunk has no visible includes, types, functions, or data structures. It is pure C preprocessor metadata: consumers combine `*_SHIFT` and `*_MASK` with register read/modify/write helpers elsewhere. The constants encode hardware bit layout and therefore act as a source-level hardware ABI.

**Integration role:** Driver code can use these symbols to pack, mask, and extract register fields for PHY lane bring-up, clock/PLL control, training/adaptation, calibration, loopback/test modes, interrupt handling, and low-level override/debug flows. The repeated lane/register naming suggests a generated register map paired with address definitions elsewhere, but no address macros are visible in this chunk.

**Risks:** Do not rename apparent misspellings such as `TRESH`, `PTTRN`, or `ORVD`; they may match generated hardware names. Reserved masks must be preserved during read-modify-write paths. Many fields use override-enable pairs, so setting a value without its corresponding `*_OVRD_EN` bit may have no effect. Several fields are split across registers, such as TX EQ pull enables/directions and timing fields, which creates risk of partial updates. The prompt chunk begins and ends mid-file, including a truncated final macro area, so completeness cannot be assumed.

**Study notes:** Treat this as register-map data, not logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`, usually over 16-bit register words with `L`-suffixed hex masks. Focus on macro families by subsystem: lane analog controls, ASIC/PCS/PMA interfaces, common PLL/power controls, FSM fast-path controls, and IRQ status/mask/clear registers.
