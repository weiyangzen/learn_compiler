## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshl.c`
Purpose: exhaustive CodeGen coverage for SVE2 `svqrshl` ACLE builtins, including signed/unsigned element types, predication modes (`_z`, `_m`, `_x`), and scalar-immediate `_n_` forms. The file validates Clang’s lowering to `llvm.aarch64.sve.{sqrshl,uqrshl}` and `.u` variants, plus the mask-handling IR around them.

Important symbols/configuration: `SVE_ACLE_FUNC` switches between explicit and overloaded ACLE spellings via `SVE_OVERLOADED_FORMS`; `CPP-CHECK` asserts C++ mangled entry points; `-fclang-abi-compat=latest`, `+sve`, and `+sve2` are required in all `RUN` lines. `_z` tests show `select`-based zeroing of inactive lanes, `_m` passes the original vector through, and `_n_*` tests show scalar shift counts being splatted with `insertelement`/`shufflevector`.

Dependencies/integration role: depends on `<arm_sve.h>`, Clang’s AArch64 SVE2 builtin definitions, LLVM AArch64 SVE intrinsics, and `FileCheck`. This is a front-end ABI/lowering regression test, not a behavioral execution test.

Risks/study notes: most coverage is pattern repetition, so update drift is likely when intrinsic naming or predication lowering changes. The visible `convert.from.svbool.nxvXi1` steps for 16/32/64-bit lanes are important: they encode the lane-width-specific predicate conversion that must remain stable. The `_x` forms are worth watching because they lower to distinct `.u` intrinsic names rather than the zeroing path used by `_z`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrnb.c`
Purpose: verifies immediate narrowing rounded saturating right-shift “bottom” builtins `svqrshrnb_n_*` for signed and unsigned inputs. Each wrapper checks direct lowering to `llvm.aarch64.sve.{sqrshrnb,uqrshrnb}` with fixed immediate values.

Important symbols/configuration: common `SVE_ACLE_FUNC` macro supports overloaded and non-overloaded ACLE names; `RUN` lines cover C and C++ with `+sve +sve2`. The tests use boundary-style immediates visible here: `1` and the element-width narrowing maxima (`8`, `16`, `32`).

Dependencies/integration role: depends on `<arm_sve.h>` and Clang’s emission of the narrowing intrinsics returning half-width element vectors packed into twice as many lanes. It acts as a direct front-end-to-LLVM IR conformance check for immediate encoding.

Risks/study notes: there is no negative/invalid-immediate coverage here, only valid encodings. The interesting detail is the type transition visible in IR: `nxv8i16 -> nxv16i8`, `nxv4i32 -> nxv8i16`, `nxv2i64 -> nxv4i32`, which is the core narrowing contract being locked down.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrnt.c`
Purpose: covers `svqrshrnt_n_*`, the “top” variant of narrowing rounded saturating right shifts where a destination vector is merged with narrowed results from a wider source vector. It checks direct lowering to `llvm.aarch64.sve.{sqrshrnt,uqrshrnt}`.

Important symbols/configuration: same `SVE_ACLE_FUNC` overloaded-form switch and dual C/C++ `RUN` coverage as sibling tests. Each function takes an existing narrow vector `op` plus a wider source `op1`, and checks immediates `1` and width-max values (`8`, `16`, `32`).

Dependencies/integration role: depends on `<arm_sve.h>` and the compiler’s mapping of ACLE top-half merge semantics into the corresponding LLVM intrinsic with the destination vector passed as the first operand. This is specifically guarding the operand ordering and result-type wiring.

Risks/study notes: the main failure mode would be operand order regression, since these APIs differ from the `_b` forms by taking a seed/destination vector. Study the IR signatures: they make the merge role explicit by passing the narrow vector through to the intrinsic rather than synthesizing it in IR.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrunb.c`
Purpose: tests `svqrshrunb_n_*`, the signed-input to unsigned-output narrowing rounded saturating right-shift bottom intrinsics. It validates lowering to `llvm.aarch64.sve.sqrshrunb.*`.

Important symbols/configuration: same ACLE name-construction macro and C/C++ plus overloaded-form matrix. Immediate coverage again uses `1` and the maximum narrowing shift for each source width (`8`, `16`, `32`).

Dependencies/integration role: depends on `<arm_sve.h>` and on Clang selecting the signed-to-unsigned narrowing intrinsic family rather than signed-signed or unsigned-unsigned variants. This file isolates the signed-source/unsigned-result conversion path.

Risks/study notes: because all cases are immediate-only and unpredicated, the main regression surface is intrinsic family selection and result type. The IR signatures clearly show the signed wide input type and unsigned narrow return type even though LLVM vector element types are just integers.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrunt.c`
Purpose: verifies `svqrshrunt_n_*`, the signed-input to unsigned-output narrowing rounded saturating right-shift top intrinsics. It checks the merge/destination form lowering to `llvm.aarch64.sve.sqrshrunt.*`.

Important symbols/configuration: same `SVE_ACLE_FUNC`, overloaded-form switch, and C/C++ coverage. Each function takes a preexisting unsigned narrow vector plus a signed wide vector, then uses immediate shifts `1` or the maximum narrowing shift.

Dependencies/integration role: depends on `<arm_sve.h>` and correct lowering of mixed signedness plus top-half merge semantics. Compared with `_runb`, this file guards the two-source merge calling convention.

Risks/study notes: operand ordering is again the fragile part, especially because signedness differs between operands and result. The test is useful as a template for spotting whether a future refactor accidentally swaps `_runb` and `_runt` lowering.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshl.c`
Purpose: large coverage file for `svqshl` saturating shift-left builtins across signed/unsigned types, predicate modes (`_z`, `_m`, `_x`), and scalar `_n_` forms. It checks lowering to `llvm.aarch64.sve.{sqshl,uqshl}` and `.u` variants, mirroring the structure of `qrshl` but without rounding.

Important symbols/configuration: `SVE_ACLE_FUNC`, `SVE_OVERLOADED_FORMS`, `CPP-CHECK`, and `-fclang-abi-compat=latest` are central setup knobs. `_z` paths visibly zero inactive lanes with `select`; non-byte element widths require `convert.from.svbool`; `_n_*` tests splat scalar shifts into vectors before calling the vector intrinsic.

Dependencies/integration role: depends on `<arm_sve.h>`, AArch64 SVE2 target enablement, and LLVM intrinsic selection. This is a high-volume front-end regression suite intended to pin down predication semantics, signed/unsigned family choice, and scalar-to-vector immediate lowering patterns.

Risks/study notes: because the file is mechanically repetitive, the important parts are the few structural differences: `_z` vs `_m` vs `_x`, signed vs unsigned intrinsic family, and vector-splat lowering for scalar shift counts. `_x` again maps to distinct `.u` intrinsic names rather than the zeroing sequence used by `_z`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshlu.c`
Purpose: tests `svqshlu_n_*`, the saturating signed-to-unsigned left-shift-by-immediate builtins, across `_z`, `_m`, and `_x` predication styles. It verifies lowering to `llvm.aarch64.sve.sqshlu.*` with constant immediates encoded directly.

Important symbols/configuration: same macro setup and C/C++ overloaded-form coverage as adjacent files. Unlike `qshl`, these wrappers take only signed input vectors plus an immediate, and the tested immediates include both `0` and width-max values (`7`, `15`, `31`, `63`).

Dependencies/integration role: depends on `<arm_sve.h>` and Clang’s mapping of signed-source/unsigned-result saturating shifts to the dedicated `sqshlu` intrinsic family. It also checks that predicated `_z` still emits explicit zeroing before the intrinsic call.

Risks/study notes: the valid-immediate edges are the main thing being pinned down here. The file is useful for studying how immediate-only predicated builtins differ from vector-shift forms: there is no splat vector, just a raw `i32` immediate in the intrinsic call.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrnb.c`
Purpose: verifies narrowing saturating right-shift bottom builtins `svqshrnb_n_*` for signed and unsigned inputs. It checks direct lowering to `llvm.aarch64.sve.{sqshrnb,uqshrnb}`.

Important symbols/configuration: shared `SVE_ACLE_FUNC` macro, overloaded-form support, C/C++ compilation, and `+sve +sve2` target gating. Immediate coverage is the same valid range pattern as sibling narrowing tests: `1` and the element-width maxima.

Dependencies/integration role: depends on `<arm_sve.h>` and Clang selecting the correct bottom-half narrowing intrinsics. This file complements `qrshrnb` by covering non-rounded saturation.

Risks/study notes: since all functions are one-line wrappers, the real value is in the `CHECK` lines documenting expected intrinsic names and type transitions. When comparing with `qrshrnb`, the only visible IR-family difference is `sqshrnb/uqshrnb` vs `sqrshrnb/uqrshrnb`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrnt.c`
Purpose: tests `svqshrnt_n_*`, the top-half merge form of narrowing saturating right shifts without rounding. It validates lowering to `llvm.aarch64.sve.{sqshrnt,uqshrnt}`.

Important symbols/configuration: same macro and `RUN` matrix as the rest of the directory. Each function seeds the result with a narrow vector and shifts/narrows a wider vector using immediate values `1` or width-max equivalents.

Dependencies/integration role: depends on `<arm_sve.h>` and on correct emission of the merge/destination operand into the LLVM intrinsic. It is the non-rounded counterpart to `qrshrnt`.

Risks/study notes: this file is mostly about preserving operand ordering and the correct intrinsic suffix. If studying the family, compare it with `qshrnb`: `_t` files always carry the destination narrow vector explicitly.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrunb.c`
Purpose: covers `svqshrunb_n_*`, the signed-input to unsigned-output narrowing saturating right-shift bottom intrinsics without rounding. It checks lowering to `llvm.aarch64.sve.sqshrunb.*`.

Important symbols/configuration: uses the standard ACLE macro pattern and tests both explicit and overloaded spellings in C and C++. The immediate set is again `1` and the maximum narrowing shift for each source width.

Dependencies/integration role: depends on `<arm_sve.h>` and guards the signed-to-unsigned narrowing intrinsic family selection. It is the non-rounded analogue of `qrshrunb`.

Risks/study notes: the visible distinction from `qshrnb` is result signedness, and from `qrshrunb` the absence of rounding. This file is short but important for catching accidental family conflation during builtin table changes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrunt.c`
Purpose: verifies `svqshrunt_n_*`, the signed-input to unsigned-output top-half merge narrowing saturating right-shift intrinsics without rounding. It lowers to `llvm.aarch64.sve.sqshrunt.*`.

Important symbols/configuration: same `SVE_ACLE_FUNC` macro, overloaded-form switch, and C/C++ `RUN` coverage. Functions take an unsigned narrow destination vector plus a signed wide source vector and use immediates `1`, `8`, `16`, or `32` depending on width.

Dependencies/integration role: depends on `<arm_sve.h>` and correct mapping of mixed-signedness merge-style narrowing to the right LLVM intrinsic. This completes the matrix with the non-rounded, unsigned-destination, top-half case.

Risks/study notes: this is another operand-order-sensitive file. Together with `qshrunb`, it documents the split between bottom-result creation and top-half merge forms, which is easy to miss if only reading ACLE names.
