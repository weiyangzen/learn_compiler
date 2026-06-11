## `sources/llvm-project/clang/lib/Headers/hexagon_protos.h`

Partial view of Clang’s Hexagon intrinsic compatibility header. This chunk is almost entirely macro aliases from public `Q6_*` intrinsic names to Clang builtin names such as `__builtin_HEXAGON_S2_asl_i_r`, `__builtin_HEXAGON_M7_vdmpy`, and `__builtin_HEXAGON_Y6_dmstart`. The comments document assembly syntax, C prototype, instruction type, and execution slots for each mapping.

Important symbol families include:

- Shift/rotate/vector shift aliases: `Q6_R_asl_*`, `Q6_P_asr_*`, `Q6_R_lsr_*`, `Q6_P_vasrh_*`, `Q6_P_vlsrw_*`, and arch-gated `Q6_*_rol_*`.
- Bit manipulation and extraction/insertion: `Q6_R_brev_R`, `Q6_R_cl0_R`, `Q6_R_ct1_P`, `Q6_R_extractu_RII`, `Q6_P_insert_PP`, `Q6_R_setbit_RI`, `Q6_p_tstbit_RR`.
- Packing, shuffling, saturation, splat/truncate/extend operations: `Q6_P_packhl_RR`, `Q6_P_shuffeb_PP`, `Q6_R_vsathb_*`, `Q6_P_vsatwh_P`, `Q6_P_vsxtbh_R`, `Q6_P_vzxtbh_R`.
- Memory/cache/data-movement builtins: circular stores like `Q6_memw_IMR_circ`, cache operations like `Q6_dccleana_A`, `Q6_l2fetch_AR`, and arch-68 data-mover controls like `Q6_dmstart_A`, `Q6_R_dmwait`.
- Floating point and audio/DSP-gated operations: `Q6_P_dfadd_PP`, `Q6_P_dfmpyll_PP`, `Q6_P_cmpyiw_PP`, `Q6_P_vdmpywacc_PP`.

Dependencies are compiler-provided Hexagon builtins and target feature macros. Availability is gated by `__HEXAGON_ARCH__` thresholds, `__HEXAGON_AUDIO__`, and `__HVX__`. At the end, this chunk includes `<hexagon_circ_brev_intrinsics.h>` unconditionally and `<hvx_hexagon_protos.h>` only when `__HVX__` is defined.

Integration role: this header is a source-level ABI/API bridge for Hexagon programmers, exposing stable Qualcomm-style `Q6_*` names while lowering directly to Clang target builtins. It is relevant to frontend builtin recognition, target-specific code generation, scheduling expectations, and compatibility with existing Hexagon DSP code.

Risks: macro aliases provide no type checking beyond the builtin call they expand to, so wrong argument widths or immediate ranges surface as compiler builtin diagnostics. Feature guards are critical: using arch- or audio-specific names without matching target flags will leave macros undefined. The repeated comments’ `__HEXAGON_ARCH___` spelling in `#endif` comments is cosmetic, but could confuse readers. Circular-memory intrinsics take pointer-like operands plus `BaseAddress`; misuse may affect generated addressing semantics.

Study notes: read the public macro name suffixes as a compact type/signature code: `R` for 32-bit register, `P` for 64-bit pair, `I` for immediate, lowercase `p` for predicate/byte-like predicate operands, and suffixes like `_sat`, `_rnd`, `_acc`, `_nac`, `_conj` for instruction modifiers. The comments are the primary map from C spelling to assembly spelling and execution slot constraints.
