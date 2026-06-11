## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

**Purpose:** Partial generated-style register field definition header for AMD DCN 3.1.2 display hardware. This chunk defines C preprocessor constants for register field shifts and masks, not executable logic. It is meant to support low-level register packing/unpacking for display blocks.

**Important symbols/configuration:** The visible macros follow the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Covered blocks include:

- `DC_PERFMON14_*` and `DC_PERFMON15_*`: display performance monitor counter control, counter state, interrupt status/ack, count value high/low, read select, clock/run-enable fields.
- `MPCC0_*` through `MPCC3_*`: multi-plane composition controls, including top/bottom source selection, OPP ID, blend mode, alpha/gain, stereo/multiview-like SM controls, update lock selection, background color components, OGAM memory power control, and status bits.
- `MPC_*`: global MPC clock control, soft reset bits for MPCC/SFR/SFT blocks, CRC control/results, perfmon event enable, bypass background color, host read rate control, DPP/OPP/MPCC pending status, vupdate lock sets, and DWB mux selection.
- `MPCC_OGAM0_*` through visible `MPCC_OGAM3_*`: output gamma/gamut remap controls, LUT index/data/control, RAMA/RAMB piecewise-linear region programming, per-channel start/end/slope/base/offset fields, and gamut remap matrix coefficient fields.

**Dependencies:** This chunk has no visible includes, functions, structs, or enums. Its consumers are expected to be C/C++ source or headers that include it and combine these constants with register addresses and register-access helper macros. The `L` suffix on masks makes them long integer constants, so consumers should handle width/signing consistently.

**Integration role:** The file is ABI/binary-tooling-relevant because these constants encode hardware register layouts. Driver code uses the shift/mask pairs to read, modify, and write specific bitfields without disturbing adjacent fields. The repeated MPCC/OGAM instance macros let common code target hardware instances 0-3 using instance-specific register names.

**Risks:** The chunk begins and ends mid-file, with the first visible line truncated and the final `MPCC_OGAM3...` block incomplete, so completeness cannot be assessed here. Any incorrect mask or shift directly causes bad hardware programming. The high repetition increases risk of silent generator/copy errors across instances. Fields such as interrupt ack/status, soft reset, memory power control, CRC update lock, and LUT programming are order-sensitive in consumers even though this header only defines bit positions.

**Study notes:** Treat this as generated hardware metadata. Verify masks by checking that each mask width matches its shift and documented field size. For example, many packed two-field registers use low 16/high 16 masks, region descriptors use LUT offset plus segment count fields, and control/status registers use single-bit flags. When debugging display composition, CRC, perfmon, OGAM, or gamut-remap behavior, these macros are the vocabulary used to map driver writes back to hardware bitfields.
