# Chunk Research: chunk_7c93feeb6dc1_0002

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-hexagon-scalar/hexagon_protos.h`
Line range: 5746-8439

## Scope

This chunk is the tail of the generated Hexagon scalar intrinsic prototype header. It consists almost entirely of comment-described C intrinsic aliases of the form `#define Q6_* __builtin_HEXAGON_*`, followed by architecture/audio feature gates, the final scalar support include, optional HVX include, and the closing header guard.

The range starts mid-entry at `Q6_P_vmpybu_RR`, continues through scalar vector multiply, shift, bit manipulation, packing, circular store, saturation, shuffle/splice, cache/control, and architecture-specific v60-v68 additions, and ends at the file-level `#endif`.

## APIs And Data Defined

- Defines 287 preprocessor aliases from Qualcomm-style `Q6_*` intrinsic names to compiler builtin symbols such as `__builtin_HEXAGON_S2_*`, `__builtin_HEXAGON_S4_*`, `__builtin_HEXAGON_M7_*`, and `__builtin_HEXAGON_Y6_*`.
- The macro API exposes scalar and packed-register types named in the comments and prototypes: `Word32`, `Word64`, `Byte`, `Float64`, and `Address`.
- The dominant API shape is value-returning register operations: `Q6_R_*` for 32-bit register results, `Q6_P_*` for 64-bit pair/vector-style results, `Q6_p_*` for predicate-byte results, and void memory/system operations for stores, cache, and data-mover controls.
- Early visible APIs finish byte multiply-reduce aliases from the previous chunk: `Q6_P_vmpybu_RR`, `Q6_P_vrmpybsuacc_PP`, `Q6_P_vrmpybuacc_PP`, `Q6_P_vrmpybsu_PP`, and `Q6_P_vrmpybu_PP`.
- Shift and rotate families cover `asl`, `asr`, `lsl`, `lsr`, and v60 `rol`, including immediate and register shift counts, 32-bit and 64-bit variants, packed halfword/word vector shifts, saturating forms, rounding forms, and accumulator/update forms using `+=`, `-=`, `&=`, `|=`, and `^=` semantics.
- Bit and field APIs include `brev`, `cl0`, `cl1`, `clb`, `ct0`, `ct1`, `normamt`, `clrbit`, `setbit`, `togglebit`, `tstbit`, negated `tstbit`, signed and unsigned `extract`, `insert`, `mask`, `parity`, and `popcount`.
- Packed data movement and lane manipulation APIs include `deinterleave`, `interleave`, `packhl`, `shuffe*`, `shuffo*`, `valignb`, `vspliceb`, `vtrune*`, `vtruno*`, sign/zero extension, splat, truncate, and rounding pack operations.
- Saturation and mixed arithmetic APIs include `vsathb`, `vsathub`, `vsatwh`, `vsatwuh`, `vasrhub`, `vasrh`, `vxaddsub*`, `vxsubadd*`, `vcnegh`, `vcrotate`, `vrcnegh`, and `vrcrotate`.
- Memory and system APIs include circular stores for byte/halfword/word/doubleword memory forms, cache maintenance and fetch operations (`dccleana`, `dccleaninva`, `dcfetch`, `dcinva`, `dczeroa`, `l2fetch`), and v68 data-mover controls (`dmlink`, `dmpause`, `dmpoll`, `dmresume`, `dmstart`, `dmwait`).
- Architecture-gated additions start at line 7819. They include v60 rotate-left forms, v62 absolute-difference and wider truncation/splat forms, v65 `!any8(vcmpb.eq(...))`, v66 double-precision add/sub, multiply-negative-accumulate, and mask creation, v67 double-precision min/max/multiply pieces, v67 audio-only clip/cround/complex multiply families, and v68 data-mover operations.
- The chunk ends by including `<hexagon_circ_brev_intrinsics.h>` unconditionally and `<hvx_hexagon_protos.h>` only when `__HVX__` is defined.

## Control Flow

There is no C runtime control flow in the header definitions themselves. Each intrinsic block is a preprocessor alias with a documentation comment that records assembly syntax, C prototype, instruction type, and execution slots.

The only visible control flow is compile-time preprocessor selection:

- Most lines from 5746 through 7817 are always emitted when this header is included under the outer file guard and target conditions established earlier in the file.
- Lines 7819-7949 expose rotate-left aliases only when `__HEXAGON_ARCH__ >= 60`.
- Lines 7951-8004 expose v62 absolute-difference, packed splat, and two-operand truncation aliases only when `__HEXAGON_ARCH__ >= 62`.
- Lines 8006-8015 expose `Q6_p_not_any8_vcmpb_eq_PP` only when `__HEXAGON_ARCH__ >= 65`.
- Lines 8017-8059 expose v66 floating-point, multiply, and mask aliases only when `__HEXAGON_ARCH__ >= 66`.
- Lines 8061-8367 alternate between v67 core floating-point additions and v67 audio-only additions gated by `__HEXAGON_ARCH__ >= 67 && defined __HEXAGON_AUDIO__`.
- Lines 8369-8433 expose v68 data-mover aliases only when `__HEXAGON_ARCH__ >= 68`.
- Lines 8436-8438 include the HVX prototype header only under `__HVX__`.

At runtime, control transfers directly to the compiler builtin selected by the macro expansion. The actual instruction selection, side effects, and register constraints are controlled by the Hexagon compiler backend, not by C code in this file.

## State And Side Effects

- The header itself declares no storage and mutates no state.
- Pure register-style aliases compute scalar or packed results when invoked by consumers. Accumulator forms conceptually combine an input accumulator with the shifted, multiplied, rounded, saturated, or bitwise result.
- Predicate aliases return `Byte` predicate values for bit tests and vector compare reductions.
- Circular store aliases have visible memory side effects and take `void **Rx` plus a base address and modifier arguments; the builtin is responsible for updating the pointer/register state according to Hexagon circular addressing semantics.
- Cache and prefetch aliases can affect cache hierarchy state without producing normal C-visible memory values. Examples include data-cache clean/invalidate/zero-address operations and L2 fetch forms.
- Data-mover aliases added for v68 expose hardware-control side effects such as starting, pausing, polling, resuming, waiting for, and linking data-mover operations.
- Floating-point aliases in v66-v67 use `Float64` pair-register operands and map to `F2` builtins; their numerical behavior is defined by Hexagon builtin semantics rather than by C arithmetic in this header.

## Dependencies

- Depends on earlier parts of `hexagon_protos.h` for the include guard, target feature setup, and typedefs or included declarations for `Word32`, `Word64`, `Byte`, `Float64`, and `Address`.
- Depends on a Hexagon-capable compiler that defines the referenced builtin names. These aliases are not portable C functions; compilation fails if the corresponding `__builtin_HEXAGON_*` symbol is unavailable for the selected target and architecture level.
- Depends on feature macros including `__HEXAGON_ARCH__`, `__HEXAGON_AUDIO__`, and `__HVX__` to expose only supported instruction families.
- Depends on `<hexagon_circ_brev_intrinsics.h>` for additional circular-addressing and bit-reversal support included immediately before the final guard close.
- Optionally depends on `<hvx_hexagon_protos.h>` when `__HVX__` is defined, tying this scalar header tail to the vector intrinsic surface for HVX-enabled builds.
- The source file is under `stdarch-gen-hexagon-scalar`, so downstream Rust/stdarch generation likely treats these macro names, comments, prototypes, and guard boundaries as source data for generated bindings or tests.

## Risks And Invariants

- Macro names are the public compatibility surface. Renaming a `Q6_*` alias or changing its suffix can break downstream generated bindings and C consumers even when the underlying builtin is unchanged.
- Each alias must map to the exact matching builtin. Many names differ only by signedness, rounding, saturation, accumulator operation, immediate/register shift count, or packed element width; a swapped builtin would compile but change instruction semantics.
- Immediate-width suffixes in the prototypes (`#u2`, `#u3`, `#u4`, `#u5`, `#u6`, `#u8`, `#s4`, `#s6`, `#s10`) are part of the contract. Consumers may rely on compiler diagnostics for illegal immediate values.
- Architecture guards are safety-critical. Exposing a v67 audio-only `M7` complex multiply without both `__HEXAGON_ARCH__ >= 67` and `__HEXAGON_AUDIO__` would let unsupported builds refer to unavailable instructions.
- Store and system/cache macros have nonlocal side effects. Treating them like ordinary value functions in generated wrappers could hide pointer updates, cache effects, or hardware control behavior.
- The range includes final file closure. Any generated chunk merge must preserve the unconditional include, conditional HVX include, and final `#endif` ordering.
- Comment spelling uses `__HEXAGON_ARCH___` with three underscores in several `#endif` comments while the actual condition uses `__HEXAGON_ARCH__`. This is harmless to preprocessing but could confuse text-based tooling that parses comments as conditions.

## Unresolved Cross-Chunk References

- The chunk starts mid-entry: the documentation block for `Q6_P_vmpybu_RR` is immediately before line 5746 and must be read from the previous chunk for the complete prototype and instruction metadata.
- Earlier chunks contain the file prologue, include guard, base typedef/include context, and earlier intrinsic families needed to understand the full generated header contract.
- Builtin semantics for every `__builtin_HEXAGON_*` target are outside this file and reside in the Hexagon compiler backend or target intrinsic documentation.
- The Rust generation code that consumes this header is outside this chunk; this report only observes the source data exposed by the header slice.
- The included headers at lines 8435 and 8437 are not visible here, so their additional macros and interactions with these scalar aliases require separate chunk reports.
