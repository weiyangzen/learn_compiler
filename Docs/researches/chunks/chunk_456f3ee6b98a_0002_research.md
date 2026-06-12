# Chunk Research: chunk_456f3ee6b98a_0002

Source: `sources/valgrind/VEX/priv/guest_mips_toIR.c`
Line range: 7690-14321

## Scope

This chunk starts at the tail of `msa_3R_10` and then covers MIPS MSA translation helpers from `msa_3R_11` through `msa_3R_1C`, plus the first part of `msa_ELM`. The ending line cuts off inside the `COPY_S.W` case of `msa_ELM`, so the `msa_ELM` implementation is incomplete in this chunk.

## APIs and Decoder Helpers

- `msa_3R_11(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x11`. It extracts `operation`, `df`, and `wt` from `cins`, translates saturating subtract and absolute subtract variants, writes vector register `wd`, and returns `0` or `-1` for unsupported encodings.
- `msa_3R_12(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x12`. It covers vector multiply, multiply-add/subtract, signed/unsigned divide, and signed/unsigned modulus.
- `msa_3R_13(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x13`. It implements dot-product and dot-product accumulate/subtract operations for signed and unsigned H/W/D element sizes.
- `msa_3R_14(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x14`. It implements shift-left double by scalar register index, splat by scalar register index, pack even/odd, and interleave lane operations.
- `msa_3R_15(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x15`. It implements vector shuffle, rounded arithmetic/logical shifts, and horizontal add/subtract operations.
- `msa_3R_1A(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x1A`. It implements floating compare/set predicates that update MSACSR and write predicate masks into `wd`.
- `msa_3R_1B(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x1B`. It implements vector floating arithmetic, fused multiply-add/subtract, exponent/format conversion, fixed-point conversion, floating min/max, and absolute-value min/max variants.
- `msa_3R_1C(UInt cins, UChar wd, UChar ws)` decodes 3R opcode `0x1C`. It implements additional floating predicates and signed Q-format multiply/accumulate/subtract operations with saturation and rounding variants.
- `msa_ELM(UInt cins, UChar wd, UChar ws)` starts the MSA ELM opcode group. This chunk covers `CFCMSA`, `CTCMSA`, `MOVE.V`, immediate shift/splat element operations, and `COPY_S.B/H` plus the beginning of `COPY_S.W`.

## Control Flow

The helpers are table-like decoders. Each extracts opcode fields from `cins`, enters a top-level `switch (operation)` or encoded ELM switch, then enters a nested `switch (df)` for element width. Successful cases emit VEX IR through `assign`, `putWReg`, `putIReg`, `stmt`, and `IRStmt_Dirty`, then `break`; invalid combinations return `-1`. Complete helpers return `0` after their switch.

For integer MSA 3R helpers, the common pattern is:

- read source vector registers with `getWReg(ws)`, `getWReg(wt)`, and sometimes the accumulator/destination register `getWReg(wd)`;
- create `IRTemp`s with `newTemp`;
- build lane-wise `Iop_*` vector expressions;
- write the translated result to `wd` with `putWReg`.

`msa_3R_12` has loop-based scalar lane extraction for B/H/W divide and modulus. The implementation extracts each lane into `IRTemp tmp[]`, performs scalar `DivS32`, `DivU32`, `DivModS32to32`, or `DivModU32to32`, masks and shifts the result, then reconstructs a V128 using `Iop_8HLto16`, `Iop_16HLto32`, `Iop_32HLto64`, and `Iop_64HLtoV128`. D-lane modulus is synthesized as `a - b * (a / b)` using 64-bit scalar operations.

`msa_3R_13` computes dot-product families by looping over source lanes in pairs. It emits per-output-lane multiply-wide operations (`MullS8`, `MullU8`, `MullS16`, `MullU16`, `MullS32`, `MullU32`), adds the pair products, and either writes the packed result or adds/subtracts it from the old `wd` value for DPADD/DPSUB.

`msa_3R_14` mixes direct vector op lowering with hand-built element selection:

- `SLD` uses scalar register `wt` as the shift count, masked per element width and narrowed with `mkNarrowTo32`.
- `SPLAT` reads an element index from scalar register `wt` and repeatedly extracts the same element into all lanes.
- Pack and interleave cases map directly to VEX lane pack/interleave ops.

`msa_3R_15` includes the most branchy integer-vector control flow in this chunk. `VSHF` reads selector bytes from old `wd` and selects lanes from `wt` or `ws` when selector bits allow, otherwise emits zero. `SRAR` and `SRLR` implement rounded arithmetic/logical shifts by forming a shifted base result and an added rounding bit with masks that suppress rounding for zero shift counts. Horizontal add/subtract cases take high or low halves of operands via fixed shifts and then add/subtract.

Floating helpers call `calculateMSACSR(ws, wt, <instruction>, 2)` before writing their vector result. Compare/set helpers in `msa_3R_1A` and `msa_3R_1C` combine VEX floating comparison masks (`CmpUN`, `CmpEQ`, `CmpLT`, `CmpLE`) with boolean vector ops for ordered/unordered predicate semantics. Arithmetic helpers in `msa_3R_1B` call `get_IR_roundingmode_MSA()` and use vector FP triops or scalar lane loops for fused operations.

`msa_ELM` first recognizes whole encoded subopcodes:

- `CFCMSA` reads MSA control registers into a GPR. `MSAIR` uses the dirty helper `mips_dirtyhelper_get_MSAIR`; `MSACSR` reads guest state; other control register numbers produce zero.
- `CTCMSA` writes `MSACSR` when the selected control register is 1, masking the value to `0x1FFFFFF`.
- `MOVE.V` copies one vector register to another.

For the default ELM path, it derives element format and immediate index `n` from `df`, then dispatches by `operation`. Covered cases include `SLDI`, `SPLATI`, `COPY_S.B`, `COPY_S.H`, and the beginning of `COPY_S.W`.

## State and Side Effects

- Vector register state is read through `getWReg` and written through `putWReg`. `putWReg` writes both the MSA register slot and the corresponding floating register low 64-bit view, so these MSA helpers also maintain the shared MIPS FPU/MSA state alias.
- Integer register state is used by scalar-index and ELM copy/control instructions through `getIReg` and `putIReg`. `putIReg` suppresses writes to architectural register zero.
- `mode64` controls GPR type (`Ity_I64` versus `Ity_I32`) and sign/zero extension in `putIReg`, `mkNarrowTo32`, and `mkWidenFrom32`.
- `MSACSR` is read by `get_IR_roundingmode_MSA`, updated by `calculateMSACSR` dirty helpers for FP compare/arithmetic instructions, and directly modified by `CTCMSA`.
- Floating compare and arithmetic instruction helpers model exception/status side effects by calling `calculateMSACSR`, which invokes `mips_dirtyhelper_calculate_MSACSR` with guest state and marks MSACSR plus source vector registers as read effects.
- `CFCMSA MSAIR` uses `mips_dirtyhelper_get_MSAIR` to materialize the implementation/version-like register value.
- Most integer-vector cases are pure IR expressions aside from destination register writes. Divide/modulo operations may depend on VEX IR semantics for exceptional divisors or overflow.

## Dependencies

This chunk depends on local translator helpers defined outside the chunk:

- register access: `getIReg`, `putIReg`, `getWReg`, `putWReg`, `getMSACSR`, `putMSACSR`;
- type adaptation: `mkNarrowTo32`, `mkWidenFrom32`, `narrowTo`, and `mode64`;
- IR construction helpers/macros: `newTemp`, `assign`, `mkexpr`, `mkU8`, `mkU32`, `mkU64`, `binop`, `unop`, `triop`, `qop`, `IRExpr_ITE`, `stmt`;
- MSACSR side-effect helpers: `calculateMSACSR`, `get_IR_roundingmode_MSA`, `mips_dirtyhelper_calculate_MSACSR`, `mips_dirtyhelper_get_MSAIR`;
- VEX IR operations for vector arithmetic, interleaving, packing, floating comparison/arithmetic, conversion, saturation, narrowing, and reinterpretation.

The helpers also rely on instruction enum constants passed to `calculateMSACSR`, such as `FCAFW`, `FCUNW`, `FADDW`, `FMADDW`, `FTQH`, `FMINAW`, `FCORW`, and related D/W variants. Their definitions are outside this chunk.

## Risks and Notable Behaviors

- The chunk begins mid-function at the tail of `msa_3R_10`; the instruction being finished before line 7709 is not fully visible here.
- The chunk ends mid-case inside `msa_ELM` `COPY_S.W`, so the report cannot cover the rest of `COPY_S.W`, `COPY_U`, `INSERT`, or later ELM cases.
- Several operations are manually reconstructed lane-by-lane, especially divide/modulo, dot product, fused FP arithmetic, `VSHF`, and signed copy extraction. These are high-risk for lane-order mistakes and endian assumptions.
- B/H/W vector division and modulus use 32-bit scalar division after sign/zero extension. There is no visible explicit divide-by-zero or signed min/-1 guard in this chunk, so behavior depends on VEX IR operation semantics or external guarantees.
- Some comments/DIP strings appear inconsistent with case names. In `msa_3R_14`, the `ILVR` cases print/comment as `ILVL.*` while using low-lane interleave ops. In `msa_3R_1C`, some H/D naming comments look suspicious, such as `MADD_Q.W` for both df cases and `MADD_Q.W`/`MADDR_Q.W` comments where H/D naming may be intended.
- In `msa_3R_1B`, some D-format cases pass W-format constants to `calculateMSACSR`, such as `FMUL.D` using `FMULW`, `FMIN.D` using `FMINW`, and `FMAX.D` using `FMAXW`. This may be intentional aliasing or a bug; the enum definitions and helper behavior are outside this chunk.
- `SPLAT` in `msa_3R_14` uses the scalar index from a GPR without obvious masking before `GetElem*`; whether out-of-range indices are impossible or tolerated depends on ISA decode rules or VEX op semantics. The immediate `SPLATI` path has bounded `n` by construction.
- `SLD` and `SLDI` have special zero-shift handling for some element widths. Missing or inconsistent zero-shift guards can matter because VEX vector shift semantics may not define shifts by full lane width the same way as the MSA ISA.
- FP absolute min/max implementations are complex boolean expressions over absolute values, NaN masks, and sign-bit reconstruction. They are sensitive to NaN, signed-zero, and tie behavior.
- `putWReg` aliases vector writes into floating-register state, which is required by the surrounding MIPS/MSA model but makes every apparent vector-only write also a floating-state side effect.

## Unresolved Cross-Chunk References

- Lines before 7690 contain the start of the `msa_3R_10` case that this chunk only finishes.
- Lines after 14321 contain the rest of `msa_ELM`, starting inside `COPY_S.W case 1`. The complete signed-copy behavior and all later ELM suboperations must be checked in the next chunk.
- The top-level MSA decoder that calls these helpers is outside this chunk; helper dispatch, MSA feature gating, and how `-1` propagates are not visible here.
- Definitions of MSACSR instruction constants and dirty helper implementations are outside this chunk, so exact exception flag/status semantics are unresolved.
- Exact VEX IR operation semantics for divide-by-zero, signed overflow, saturating Q-format operations, and vector `GetElem` index validity are external to this source range.
