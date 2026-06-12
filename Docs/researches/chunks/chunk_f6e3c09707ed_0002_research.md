# Chunk Research: chunk_f6e3c09707ed_0002

Source path: `sources/valgrind/VEX/priv/guest_mipsdsp_toIR.c`
Line range: 6240-9680

## Scope

This chunk is the closing part of Valgrind VEX's MIPS DSP ASE instruction translator. It starts inside the `SHRAV_R.QB` case of `disDSPInstr_MIPS_WRK_Special3_SHLL_QB`, then contains the remainder of that decoder family, the complete `ADDUH_QB`, `DPAW_PH`, and `APPEND` Special3 decoder helpers, the Special3 function-field dispatcher, and the exported `disDSPInstr_MIPS_WRK` opcode dispatcher.

The code translates decoded 32-bit MIPS instructions (`cins`) into VEX IR statements. It is not an interpreter: each case builds IR expressions with `newTemp`, `assign`, `unop`, `binop`, `IRExpr_ITE`, `putIReg`, `putAcc`, and `putDSPControl`, then returns `0` for handled encodings or `-1` for unsupported switch arms.

## APIs And Decoder Surface

- `disDSPInstr_MIPS_WRK_Special3_SHLL_QB(cins)` is partially visible. The chunk includes the tail of `SHRAV_R.QB` and complete cases for packed halfword and word shifts:
  - `SHLL.PH`, `SHRA.PH`, `SHLLV.PH`, `SHRAV.PH`
  - `SHLL_S.PH`, `SHRA_R.PH`, `SHLLV_S.PH`, `SHRAV_R.PH`
  - `SHLL_S.W`, `SHRA_R.W`, `SHLLV_S.W`, `SHRAV_R.W`
  - `SHRL.PH`, `SHRLV.PH`
- `disDSPInstr_MIPS_WRK_Special3_ADDUH_QB(cins)` decodes halving, rounded halving, and multiply DSP operations selected by `sa`: `ADDUH.QB`, `SUBUH.QB`, `ADDUH_R.QB`, `SUBUH_R.QB`, `ADDQH.PH`, `SUBQH.PH`, `ADDQH_R.PH`, `SUBQH_R.PH`, `MUL.PH`, `MUL_S.PH`, `ADDQH.W`, `SUBQH.W`, `ADDQH_R.W`, `SUBQH_R.W`, `MULQ_S.W`, and `MULQ_RS.W`.
- `disDSPInstr_MIPS_WRK_Special3_DPAW_PH(cins)` decodes accumulator-oriented dot-product and multiply-accumulate instructions selected by `sa`: `DPA.W.PH`, `DPS.W.PH`, `MULSA.W.PH`, unsigned byte dot products, Q-format saturating dot products, cross-lane variants, and saturating accumulate variants such as `DPAQ_SA.L.W`, `DPSQ_SA.L.W`, `MAQ_SA.W.PHL/PHR`, `DPAQX_SA.W.PH`, and `DPSQX_SA.W.PH`.
- `disDSPInstr_MIPS_WRK_Special3_APPEND(cins)` decodes bit packing operations selected by `sa`: `APPEND`, `PREPEND`, and `BALIGN`.
- `disDSPInstr_MIPS_WRK_Special3(cins)` dispatches Special3 `function` values to the specific helper families, including helpers defined before this chunk.
- `disDSPInstr_MIPS_WRK(cins)` is the exported entry point for this source file's DSP decoder. It dispatches opcode `0x00` to Special, `0x1C` to Special2, and `0x1F` to Special3.

## Control Flow

The local control-flow pattern is switch-driven decoding:

1. Extract instruction fields with helpers such as `get_rs`, `get_rt`, `get_rd`, `get_sa`, `get_acNo`, `get_function`, and `get_opcode`.
2. Select an instruction implementation by `sa`, `function`, or opcode.
3. Assert 32-bit guest mode with `vassert(!mode64)` for every visible instruction case.
4. Allocate typed IR temporaries, build lane-wise arithmetic or bit-manipulation expressions, and emit guest-state writes.
5. `break` from handled cases and return `0`; unsupported case defaults return `-1`.

Within cases, most control flow is encoded as IR conditionals rather than C branches. Examples include zero shift amounts preserving the source register, saturation choosing `0x7fff`, `0x8000`, `0x7fffffff`, or `0x80000000`, and accumulator saturation selecting 64-bit min/max values. C-level `if` branches are used where the immediate shift amount is known at translation time, especially for `rs == 0`, `rd == 0`, `rd == 1`, `rd == 31`, and the `BALIGN` special cases.

## State And Data Effects

- General-purpose integer registers are read with `getIReg(rs/rt)` and written with `putIReg(rd/rt, ...)`.
- Accumulators `ac0` through `ac3` are read with `getAcc(ac)` and written with `putAcc(ac, ...)`; writes to `ac0` also maintain HI/LO compatibility in the helper defined before this chunk.
- `DSPControl` is updated with sticky overflow/saturation flags. This chunk uses masks including `0x400000` for shift overflow, `0x00200000` for multiply overflow, and `1 << (ac + 16)` or equivalent for accumulator-specific overflow flags.
- Packed byte and halfword instructions decompose 32-bit registers with `Iop_32to16`, `Iop_32HIto16`, `Iop_16to8`, and `Iop_16HIto8`, then rebuild results with `Iop_8HLto16`, `Iop_16HLto32`, and bitwise OR.
- Signedness is instruction-specific: arithmetic shifts and Q-format multiply use signed extensions (`Iop_8Sto32`, `Iop_16Sto32`, `Iop_32Sto64`, `Iop_MullS32`), while unsigned byte dot products and logical shifts use unsigned extensions or `Iop_Shr32`.
- Saturating instructions both clamp destination values and set `DSPControl`; non-saturating halving operations generally just compute truncated or rounded half results.

## Dependencies

- Local helper definitions outside or before this range provide `putDSPControl`, `putAcc`, `getDSPControl`, `getAcc`, `getIReg`, `putIReg`, `putHI`, `putLO`, field extractors, and decode logging via `DIP`.
- The implementation depends on VEX IR constructors and opcodes from `libvex_ir.h`, including integer conversions, shifts, multiplies, comparisons, `IRExpr_ITE`, and packed halving ops such as `Iop_HAdd8Ux4`, `Iop_HSub8Ux4`, and `Iop_HSub16Sx2`.
- Guest-state layout comes from MIPS guest headers and helpers such as `VexGuestMIPS32State`, `accumulatorGuestRegOffset`, and `mode64`.
- Dispatch integration depends on opcode/function grouping in the surrounding MIPS front end: only opcode `0x1F` reaches the Special3 dispatcher that owns most of this chunk.

## Risks And Invariants

- The chunk starts mid-case. Lines 6240-6275 complete `SHRAV_R.QB`; the field extraction, temp declarations, and first two byte lanes are in the previous chunk.
- Shift counts must be masked correctly: variable byte/halfword operations use low 3 or 4 bits, while word operations use low 5 bits. Incorrect masks change architectural behavior for large shift operands.
- Several rounded shift cases compute `shift_amount - 1`; they rely on zero-shift guards or IR conditionals to avoid meaningful use of the underflowed amount.
- Saturation and flag-setting logic is duplicated across lanes and cases. Copy/paste mistakes are plausible; this chunk already contains repeated identical `putDSPControl` calls in `SHLL.PH` and `SHLL_S.PH` high-half handling.
- Many `DSPControl` writes read the current value after earlier writes in the same translated instruction. The order of emitted IR statements is therefore part of the intended sticky-flag behavior.
- Accumulator saturation in `DPAQ*_SA`/`DPSQ*_SA` cases compares high/low halves manually. Signed carry/borrow and sign-extension checks are delicate and should be validated against the MIPS DSP ASE specification or existing tests before modification.
- `APPEND`, `PREPEND`, and `BALIGN` sometimes do nothing for selected immediate values (`PREPEND rd == 0`, `BALIGN rd == 0 or 2`). That may be intentional architecture behavior, but it is a visible no-write path.
- The `DIP` strings are diagnostic-only but can mislead debugging if mismatched; examples in this range include minor formatting inconsistencies such as missing commas in some multiply/accumulate strings.

## Unresolved Cross-Chunk References

- The beginning of `disDSPInstr_MIPS_WRK_Special3_SHLL_QB`, including its local variable declarations and the first part of `SHRAV_R.QB`, is before line 6240.
- Earlier Special3 helpers dispatched by `disDSPInstr_MIPS_WRK_Special3` are outside this chunk: `ABSQ_SPH`, `EXTR_W`, `LX`, `INSV`, `ADDU_QB`, and `CMPU_EQ_QB`.
- Special and Special2 opcode dispatch targets, reached by the exported `disDSPInstr_MIPS_WRK`, are defined earlier in the same source file.
- Exact architectural intent for DSPControl bit positions, accumulator numbering, and instruction field extraction is defined by helpers and MIPS DSP ASE documentation outside this chunk.
- Tests or translator callers that exercise this decoder are not visible here, so behavioral coverage for saturation, rounding, and no-write immediate cases cannot be confirmed from this range alone.
