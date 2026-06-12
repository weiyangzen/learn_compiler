# Chunk Research: chunk_f2d931212540_0011

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 161687-177366

## Scope

This chunk is a JSON metadata slice from the Arm intrinsics database used by `stdarch` generation. The range begins in the tail of the preceding `svrsubhnt[_u32]` record, contains 474 visible `name` entries, and ends at the separator/header for the next record after `svstnt1w_scatter[_u64base]_offset[_u64]`. All visible entries target `Architectures: ["A64"]`; 318 visible entries are tagged `SIMD_ISA: "SVE"` and 156 are tagged `SIMD_ISA: "SVE2"`.

The records describe intrinsic APIs, argument and return type signatures, abstract register binding requirements in `Arguments_Preparation`, and expected instruction mnemonics. This file has no executable control flow itself; the effective control flow is how the downstream generator iterates each object and converts schema fields into Rust/C intrinsic declarations, target feature gating, argument validation, and instruction test expectations.

## API Families Covered

The visible APIs are all SVE/SVE2 `sv*` intrinsics. Major families:

- `svrsubhnt[_u64]`: SVE2 reverse subtract high-narrow top variant. The chunk also starts with the tail of the preceding `svrsubhnt[_u32]` record.
- `svsbclb` / `svsbclt`: SVE2 subtract with carry long bottom/top for unsigned 32- and 64-bit lanes, with scalar `_n_` and vector forms.
- `svscale`: SVE floating-point scale for `f16`, `f32`, and `f64`, including vector exponent and scalar `_n_` exponent forms, each with `_m`, `_x`, and `_z` predication variants.
- `svsel`: SVE predicate-controlled select for predicates, floats, signed ints, and unsigned ints across `b/h/s/d` lane widths.
- `svset2`, `svset3`, `svset4`: SVE tuple element replacement APIs for tuple arities 2, 3, and 4 over float, signed, and unsigned element types. These entries have signatures and architecture tags but no explicit `instructions` field in this chunk.
- `svsetffr`: SVE first-fault-register state setter with no arguments and `void` return.
- `svshllb` / `svshllt`: SVE2 signed/unsigned shift-left-long bottom/top with immediate shift amounts and widening return types.
- `svshrnb` / `svshrnt`: SVE2 shift-right-narrow bottom/top with immediate shift amounts. The top forms consume an `even` vector tied to the output.
- `svsli`, `svsra`, `svsri`: SVE2 shift/insert and shift-accumulate families with immediate operands and tied accumulator/destination operands.
- `svsm4e`, `svsm4ekey`: SVE2 SM4 crypto round/key instructions over `svuint32_t`.
- `svsplice`: SVE predicate-guided splice for float, signed, and unsigned vector types.
- `svsqadd`: SVE2 signed saturating add of signed input into unsigned destination forms, including scalar `_n_` and vector inputs, with `_m`, `_x`, and `_z` predication.
- `svsqrt`: SVE floating-point square root for `f16`, `f32`, and `f64` in `_m`, `_x`, and `_z` predication forms.
- `svst1`: SVE contiguous stores for base pointer plus predicate/data, including vector-numbered `vnum` addressing and scatter forms with base vectors, scalar offsets, vector indices, and vector offsets.
- `svst1b`, `svst1h`, `svst1w`: SVE narrow stores for wider vector data into byte/half/word memory elements, with scatter and `vnum` variants.
- `svst2`, `svst3`, `svst4`: SVE structure stores for tuple data, including `vnum` variants.
- `svstnt1`: SVE non-temporal contiguous store and `vnum` variants.
- `svstnt1_scatter`, `svstnt1b_scatter`, `svstnt1h_scatter`, partial `svstnt1w_scatter`: SVE2 non-temporal scatter stores. The chunk ends before the full `svstnt1w_scatter` family is complete.

Instruction mnemonics visible in this chunk include `RSUBHNT`, `SBCLB`, `SBCLT`, `FSCALE`, `SEL`, `SETFFR`, `SSHLLB`, `USHLLB`, `SSHLLT`, `USHLLT`, `SHRNB`, `SHRNT`, `SLI`, `SM4E`, `SM4EKEY`, `SPLICE`, `UQADD`, `USQADD`, `FSQRT`, `SSRA`, `USRA`, `SRI`, `ST1B`, `ST1H`, `ST1W`, `ST1D`, `ST2*`, `ST3*`, `ST4*`, and non-temporal `STNT1*`.

## Schema And Generation Semantics

Each full object normally follows this structure:

- `SIMD_ISA`: feature grouping, primarily `SVE` or `SVE2`.
- `name`: intrinsic name template. Bracketed fragments encode overloaded type suffixes and addressing variants, for example `svst1_scatter_[s64]index[_u64]`.
- `arguments`: ordered API parameters with C ACLE-style types such as `svbool_t`, `svuint64_t`, `svfloat32_t`, pointer types, and scalar immediates.
- `return_type`: `value` is either a vector/predicate/tuple type or `void` for stores/state setters.
- `Arguments_Preparation`: maps API arguments or derived expressions to operand/register classes. This is present for instruction-backed operations, but is absent from tuple `svset2/3/4` records.
- `Architectures`: all visible records are `A64`.
- `instructions`: one or more expected instruction sequences. Some records offer both a direct instruction and a `MOVPRFX` plus instruction sequence for tied/predicated destructive encodings.

Notable operand/register conventions visible here:

- Predicate arguments use `Pg.B`, `Pg.H`, `Pg.S`, or `Pg.D`, matching lane element width.
- Vector operands use width-specific `Z...` classes such as `Zop1.B`, `Zop2.H`, `Zdata.S`, `Zbases.D`, and `Zoffsets.D`.
- Tied destination/input operands use `Ztied`, `Ztied1`, or mixed alternatives such as `Zop1.S|Ztied1.S`. These guide lowering where the architectural instruction overwrites one source or may require a prefix move.
- Scalar base pointers bind to `Xbase`; scalar offsets or scaled indices bind to `Xoffset`; `vnum`-derived contiguous-store offsets bind to `Xindex`.
- Scalar duplicated vector operands in `_n_` forms bind with `[*]`, for example `Zop2.H[*]` or `Zop3.D[*]`.
- Derived preparation keys encode address scaling directly, for example `index * 4`, `index * 8`, `indices * 2`, `indices * 8`, `vnum * svcntw()`, and `vnum * svcntd()`.

## Control Flow Interpretation

The downstream generation path likely performs a linear pass over this JSON array. For each complete record in this chunk, it should:

1. Read `SIMD_ISA` and `Architectures` to decide availability and target gating.
2. Parse the intrinsic `name` template to derive exposed function names, overloaded suffixes, addressing mode naming, and type-specific variants.
3. Parse the ordered `arguments` and `return_type` to emit function signatures or to validate an existing signature surface.
4. Use `Arguments_Preparation` to bind each source-level argument, or derived address expression, to the register role expected by the instruction template.
5. Use `instructions` to generate expected assembly patterns or tests. Multiple instruction arrays represent accepted alternatives, not sequential control branches at source API level.

The `_m`, `_x`, and `_z` suffixes are an important generation-time branch point:

- `_m` and `_x` forms often allow either a direct destructive instruction or `MOVPRFX` plus operation, with source/destination tied as `Zop1.*|Ztied1.*`.
- `_z` forms generally require `MOVPRFX` first and do not use the same tied `op1` binding, because inactive lanes are zeroed.
- Store families do not return values and do not use tied output state. Their control-flow relevance is address-mode selection from the intrinsic name and `Arguments_Preparation`.

Tuple `svset2/3/4` entries are likely handled specially by the generator because they have no `instructions` or `Arguments_Preparation`; they describe tuple mutation APIs rather than direct one-instruction assembly checks in this JSON.

## State And Side Effects

Most non-store entries are pure vector/predicate transforms from the API perspective, with state encoded only in operand bindings. The main exceptions:

- `svsetffr` writes architectural SVE first-fault-register state via `SETFFR`; it has no arguments and returns `void`.
- `svst1*`, `svst2*`, `svst3*`, `svst4*`, `svstnt1*`, and scatter variants write memory and return `void`.
- Non-temporal store forms (`svstnt1*`) have cache/memory-system semantics beyond an ordinary store and must stay correctly distinguished from `svst1*`.
- Predicated store forms only store active lanes under `pg`, with lane width determined by `Pg.*` and data register width.

Important implicit state carried by metadata:

- Immediate ranges for shifts are part of validation state. `svshll*` allows shifts from 0 to element-width-minus-one; `svshr*` and `svsri*` use 1 through element width; `svsli*` uses 0 through element-width-minus-one; `svsra*` uses 1 through element width.
- Narrowing/top operations preserve or merge "even" lanes through tied operands such as `Ztied.B`, `Ztied.H`, and `Ztied.S`.
- Address calculations are encoded declaratively in keys, not in a separate field. For example `index * 2` for halfword scatter, `index * 4` for word scatter, `index * 8` for doubleword scatter, and `vnum * svcnt*()` for vector-numbered contiguous stores.

## Dependencies

Visible dependencies include:

- Arm ACLE type names: `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, signed/unsigned SVE vector types, tuple types such as `svuint32x4_t`, and scalar C integer/float pointer types.
- AArch64/SVE/SVE2 architectural features and instruction mnemonics. Every record in the range lists `A64`; SVE2-only instruction families must not be exposed under plain SVE gating.
- The stdarch intrinsic data schema: consumers must understand `SIMD_ISA`, bracketed `name` templates, `arguments`, `return_type.value`, `Arguments_Preparation`, `Architectures`, and `instructions`.
- Register-role vocabulary used by the generator or test harness: `Pg.*`, `Zop*.*`, `Zdata.*`, `Zbases.*`, `Zindices.*`, `Zoffsets.*`, `Ztied*.*`, `Xbase`, `Xoffset`, and `Xindex`.
- Helper naming or expression semantics for `svcntb()`, `svcnth()`, `svcntw()`, and `svcntd()` in `vnum` address preparation.

## Risks

- The chunk boundaries split JSON object context. Line 161687 starts inside the previous `svrsubhnt[_u32]` object, and line 177366 is the opening separator for the next object. Any per-chunk parser that expects standalone JSON will fail unless it expands to object boundaries.
- Tuple `svset2/3/4` records omit `Arguments_Preparation` and `instructions`. A generator path that assumes these fields always exist for all records would mishandle this family.
- Some store entries repeat identical instruction alternatives, for example contiguous `svst1` and many `vnum` forms list the same `ST1*` mnemonic twice. This may be intentional to cover addressing encodings, but a naive de-duplicator could accidentally erase expected test multiplicity or addressing-mode distinctions.
- Address scaling is embedded in string keys such as `index * 4` and `indices * 8`. Consumers relying on ad hoc string matching are vulnerable to spelling drift and must distinguish scalar `index`/`offset` from vector `indices`/`offsets`.
- Predicate lane width must match data/address vector width. Scatter records combine `Pg.S`/`Zbases.S` for 32-bit base vectors and `Pg.D`/`Zbases.D` for 64-bit base vectors; mismatches would produce invalid assembly expectations.
- `_m`, `_x`, and `_z` forms share many signatures but have different tied-register and `MOVPRFX` expectations. Treating them as spelling-only variants can break zeroing or merging semantics.
- SVE vs SVE2 gating is mixed in a contiguous alphabetical-ish region. Store families are mostly SVE, but non-temporal scatter stores and arithmetic narrowing/crypto families are SVE2. Any range-based or family-prefix-only gate inference is risky.
- Pointer signedness and element width matter in scatter/narrow stores. Many pairs differ only by `int8_t *` versus `uint8_t *` or signed versus unsigned data vector type while mapping to the same instruction mnemonic.

## Unresolved Cross-Chunk References

- The chunk begins after the `name` and most fields for `svrsubhnt[_u32]`; only its tail is visible. The preceding chunk is needed to describe that API completely.
- The chunk ends immediately before the rest of the `svstnt1w_scatter` family. The next chunk is needed for `svstnt1w_scatter[_u64base_s64]`, `_u64base_u64`, and vector-index/offset forms, if present.
- Earlier `svrsubhnb` / `svrsubhnt` related records likely establish the full signed/unsigned and bottom/top pattern for reverse-subtract high-narrow operations.
- Later store chunks likely continue non-temporal scatter widths beyond word stores and may include additional `STNT1W`/`STNT1D` variants that complete the addressing-mode matrix.
- The schema definition and generator code are outside this chunk. In particular, exact semantics of bracketed name templates, duplicate instruction arrays, missing `instructions` on tuple setters, and register role strings must be confirmed against the stdarch data generator.
