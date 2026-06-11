## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

**Purpose:** This chunk is a generated-style hardware register bitfield header for AMD DCN 3.2.0 display PHY registers. It defines `__SHIFT` and `_MASK` constants for 16-bit register fields, primarily under the `C20_PHY_CR2_*` namespace.

**Important symbols/configuration:** The visible definitions cover common PHY control/status, MPLL A/B configuration, SRAM/firmware metadata, power-gating overrides, lane 0 TX/RX ASIC override inputs/outputs, TX/RX power-state controls, TX DCC/equalization/statistics, clock alignment, LBERT patterns, analog TX control/status, and RX VCO/equalizer controls. Naming consistently encodes register block, register name, field name, and whether the constant is a shift or mask.

**Dependencies:** No includes, types, functions, or inline helpers are visible in this chunk. These macros are intended to be consumed by register access code elsewhere, likely via read-modify-write helpers that combine `MASK` and `SHIFT`.

**Integration role:** This file is part of ABI-adjacent hardware programming data: driver code depends on these constants matching the ASIC register specification exactly. The macros provide the bit layout needed to program display PHY PLLs, power sequencing, lane TX/RX behavior, calibration, loopback/test, and status polling.

**Risks:** Any incorrect mask or shift can silently program the wrong hardware bits. Reserved fields are explicitly named and masked, so callers must avoid writing reserved bits unless the surrounding driver deliberately preserves register contents. The chunk starts and ends mid-file, including a truncated opening token and truncated final macro area, so this view cannot validate include guards, generation metadata, or the full register set.

**Study notes:** Treat this as data, not logic. Useful patterns are repeated: single-bit override fields usually have paired `*_VAL` and `*_OVRD_EN` bits; status registers expose `*_DONE`, `*_ACK`, `*_STATE`, or calibration result fields; lane 0 has parallel TX and RX sections with ASIC input, override input, output/status, power-state, timing, and analog bridge fields.
