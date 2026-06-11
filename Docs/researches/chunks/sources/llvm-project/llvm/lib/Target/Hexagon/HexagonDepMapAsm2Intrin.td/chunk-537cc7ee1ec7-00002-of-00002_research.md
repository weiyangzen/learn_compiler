## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepMapAsm2Intrin.td`

This TableGen chunk maps Hexagon HVX LLVM intrinsics to target instruction patterns using `def: Pat<...>` entries. Each pattern lowers an `int_hexagon_*` intrinsic node to a corresponding `V6_*` machine instruction, guarded by subtarget feature predicates in `Requires<[...]>`.

Important symbols and configuration:
- Intrinsic names follow `int_hexagon_V6_*`, with paired 64-byte and 128-byte variants. The `_128B` intrinsic variants usually lower to the same instruction mnemonic but require `UseHVX128B`; non-suffixed forms require `UseHVX64B`.
- Target instruction symbols are `V6_*`, for example `V6_vaddcarryo`, `V6_vmpy_qf32`, `V6_vconv_qf16_hf`, and `V6_valign4`.
- Operand register classes include `HvxVR`, `HvxWR`, `HvxQR`, `IntRegs`, `IntRegsLow8`, and `ModRegs`.
- Immediate/register operand predicates include `u2_0ImmPred_timm`.
- Feature gates include architecture/HVX-version predicates: `UseHVXV65`, `UseHVXV66`, `UseHVXV68`, `UseHVXV69`, `UseHVXV73`, `UseHVXV79`, `UseHVXV81`, plus `HasV79`.
- Floating/qfloat-related instructions often require `UseHVXQFloat` in addition to HVX width and version predicates.

Visible instruction groups:
- Tail of V65 scatter mappings: `vscattermw_add`, `vscattermwq`.
- V66 carry/rotate/saturate operations: `vaddcarryo`, `vaddcarrysat`, `vasr_into`, `vrotr`, `vsatdw`, `vsubcarryo`.
- V68 floating and qfloat-heavy HVX operations: half/single/qfloat add/sub/multiply, conversions, min/max, comparisons, neg/abs, and mixed-type multiply/accumulate forms.
- V69 narrowing/saturating arithmetic shift and multiply forms.
- V73 bfloat-related conversions, comparisons, min/max, add/sub/multiply.
- V79 qfloat extension accessors, f8/hf conversions and arithmetic, runtime multiply forms, and qfloat merge.
- V81 expanded qfloat conversion, abs/neg/log2/equality, mixed subtract, and `valign4`.

Dependencies and integration role:
- This file participates in LLVM Hexagon instruction selection. These `Pat` definitions are consumed by TableGen to generate matcher tables that select Hexagon HVX machine instructions from LLVM intrinsic DAG nodes.
- Correctness depends on separately defined intrinsic records, instruction records, register classes, operand predicates, and subtarget feature predicates. Those definitions are not visible in this chunk.
- The file bridges frontend/builtin intrinsic exposure and backend codegen: if a C/C++ Hexagon intrinsic lowers to one of these `int_hexagon_*` nodes, these patterns decide the final HVX opcode under the active CPU/HVX feature set.

Risks:
- The mapping is repetitive and easy to desynchronize: a wrong register class, missing `_128B` variant, or incorrect feature predicate would silently affect instruction selection availability.
- Some V79 entries use `HasV79` while nearby qfloat-extension entries use `UseHVXV79`; that distinction is visible but not explainable from this chunk alone, so changes should preserve the existing predicate convention unless verified elsewhere.
- QFloat gating is inconsistent by instruction family: some `hf`/`sf` operations require `UseHVXQFloat`, while similarly named `_hf_hf` or `_sf_sf` forms do not. That may be intentional based on instruction semantics, but it is a high-risk area for mechanical edits.
- Both 64B and 128B intrinsic variants lower to the same instruction symbol, so the width predicate is the main differentiator. Mis-gating could allow codegen for the wrong HVX vector length.

Study notes:
- Read each entry as: “when this intrinsic appears with these operand classes, select this Hexagon instruction if these subtarget features are enabled.”
- The suffixes encode data types and forms: `hf` half-float, `sf` single-float, `bf` bfloat, `f8` 8-bit float-like form, `qf16/qf32` qfloat forms, `_acc` accumulator forms, and `_and/_or/_xor` predicate-combine comparison forms.
- For adding or auditing an intrinsic mapping, compare the base and `_128B` pair, then check HVX version, width predicate, QFloat predicate, and operand classes together.
