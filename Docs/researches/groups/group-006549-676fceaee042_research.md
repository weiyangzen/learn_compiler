## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrFormats.td`
Purpose: core TableGen format library for PowerPC instructions. It defines the reusable encoding skeletons that later `.td` files instantiate, including 32-bit, 64-bit/joined, prefixed, scalar, vector, VSX, MMA-adjacent, pseudo, and memory-op forms.

Important symbols/configuration:
- `class I` is the base 32-bit instruction record. It sets `Size = 4`, opcode placement, operand/asm/itinerary wiring, and several PowerPC-specific `TSFlags` bits.
- `TSFlags` packing is ABI/tooling-relevant: `PPC970_*` scheduling bits, `XFormMemOp`, `Prefixed`, `SExt32To64`, `ZExt32To64`, `MemriOp`. The file explicitly says these must stay aligned with `PPCInstrInfo.h`.
- `class I2` is the 64-bit “two joined instructions” encoding used for composite emissions; scheduling/classification comes from the first instruction.
- Form families cover ISA encoding layouts: `IForm`, `BForm*`, `SCForm`, `DForm*`, `DSForm_1`, `DXForm`, `DQ*`, many `XForm*`, `XX1/2/3/4Form`, `XLForm*`, `XFXForm*`, `XFLForm*`, `XSForm_1`, `XOForm*`, `AForm*`, `MForm*`, `MD/MDSForm`, `VA/VX/VXR`, `Z22/Z23`.
- Pseudo infrastructure: `PPCEmitTimePseudo`, `PPCCustomInserterPseudo`, `PPCPostRAExpPseudo`, `PseudoXFormMemOp`.

Dependencies/integration:
- Depends on LLVM TableGen base classes like `Instruction`, `InstrItinClass`, DAG patterns, and PowerPC-specific conventions such as `isRecordForm`, `isPPC64`, `PI`/prefixed handling elsewhere.
- Later files such as `PPCInstrFuture.td` and `PPCInstrHTM.td` build directly on these classes rather than spelling out raw bit layouts.
- Encodings here drive MC emission, asm parsing/printing, instruction selection patterns, scheduling metadata, and relation-model metadata via `BaseName`/`Interpretation64Bit`.

Risks:
- Bitfield mistakes are easy because many classes manually splice split operands (`XT{5}`, rotated `SPR`, scattered immediates, prefixed upper/lower halves).
- `RC` is sometimes declared only to satisfy generic record-form machinery, even when architecturally synthetic (`DForm_2`); downstream consumers must respect that nuance.
- `MemriOp`, `XFormMemOp`, `Prefixed`, and extension flags affect backend behavior indirectly through `TSFlags`, so silent drift from consumers is dangerous.
- Composite/pseudo classes can obscure whether an instruction is real, emit-time only, or post-RA expanded.

Study notes:
- Start with `I` and `I2`, then trace one representative family each: `DForm_*`, `XForm_base_r3xo`, `XX3Form`, `XLForm_2`, `XOForm_1`.
- Watch naming conventions: suffixes usually indicate operand omissions/fixed fields (`_memOp`, `_ext`, `_zero`, `_swapped`, `_Rc`).
- This file is the encoding vocabulary for the whole PPC backend; reading later instruction-definition files is much easier once these templates are mapped.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrFuture.td`
Purpose: defines “ISA Future” PowerPC instructions, including scalar/system ops, prefixed immediate forms, future vector/paired-vector crypto and arithmetic ops, plus SelectionDAG patterns and assembly aliases.

Important symbols/configuration:
- New helper formats tailor future encodings on top of base `I`: `XForm_RS5`, `XOForm_RTAB5_L1`, `VXForm_VRTB5_*`, `VXForm_VRTAB5`, `XX3Form_*`, `8RR_XX4Form_XTABC6_P`, `MLS_DForm_R_SI32_RTA5`.
- `multiclass XOForm_RTAB5_L1r` emits normal and record forms together, setting `BaseName` and `RecFormRel`; `_rec` definitions additionally set `Defs = [CR0]`.
- Predicate partitioning is central:
  - `[IsISAFuture]` for scalar/system forms like `SUBFUS`, `TLBSYNCIO`, `TLBIEP`, `MTLPL`.
  - `[IsISAFuture, PrefixInstrs]` for prefixed immediate `PADDIS`/`PADDIS8`.
  - `[HasFutureVector]` for new vector loads/stores, unpack/compare, AES/GF/ECC/PQC ops.
  - `[HasFutureVector, PairedVectorMemops]` gates paired-vector instructions/patterns.
- `Interpretation64Bit = 1` plus `isCodeGenOnly = 1` is used for 64-bit-only twins such as `TLBIEP8`, `MTLPL8`, `PADDIS8`.

Dependencies/integration:
- Reuses base forms from `PPCInstrFormats.td` such as `XX1Form_memOp`, `XForm_RSB5_UIMM2`, and register classes like `gprc`, `g8rc`, `vsrc`, `vsrprc`.
- SelectionDAG patterns bind new instructions to PPC intrinsics (`int_ppc_*`), generic ops (`add`, `sub`, `mul`, `rotl`), and load/store nodes.
- `COPY_TO_REGCLASS` with `RCCp.*ToVSRC` mediates register-class adaptation for VSX/paired-vector instructions.
- Aliases expose friendlier mnemonics (`plis`, `psubis`, fixed AES key-size names, `xxgfmul128gcm/xts`).

Risks:
- Many ops rely on immediate subfields (`u1imm/u2imm/u3imm`, `M`, `P`, `S*`), so assembler/parser and pattern typing must stay aligned.
- 32-bit/64-bit paired definitions share mnemonics; `Interpretation64Bit` is what lets relation tables disambiguate them.
- Some vector patterns intentionally use high `AddedComplexity = 400` to beat older AltiVec matches; this is powerful but can create surprising selection precedence.
- Prefixed forms encode PC-relative behavior through `PCRel`/`isPCRel`; any mismatch here affects relocation semantics, not just instruction matching.

Study notes:
- Read by predicate blocks rather than top-to-bottom; each block represents a feature gate exposed by subtarget flags.
- The anonymous `Pat` sections are as important as the `def`s: they show which LLVM IR/intrinsics actually reach these instructions.
- Good anchor instructions for study: `PADDIS`, `LXVPRL`, `XXAESENCP`, `XXGFMUL128`, `XVADDUWM`, `XXMULMUL`.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrFutureMMA.td`
Purpose: adds ISA Future MMA-related instruction definitions, custom SelectionDAG nodes for 256/512-bit data movement into MMA accumulator structures, cryptographic/hash helpers, prefixed masked MMA variants, and aliases.

Important symbols/configuration:
- New SDAG type profiles/nodes:
  - `SDT_PPCInst512`, `SDT_PPCInst256`
  - `PPCInst512`, `PPCInst512Hi`, `PPCInst256`
  These model backend-only pack/unpack operations between paired VSX vectors and MMA accumulator-like values.
- Encoding helpers target accumulator layouts and prefixed mask-bearing forms: `XX3Form_AT3_XABp5_P1`, `XX2Form_AT3_XBp5_P2`, `XForm_ATB3`, `XX3Form_AT3_XAp5B6`, `MMIRR_*`, `XForm_AT3_T1_AB3`, `XForm_ATp2_SR5`, `XX2Form_AT3_XB6_ID2_E1_BL2`.
- Multiclasses generate large instruction families with systematic variants:
  - `DMR_UM_*` for unsigned multiply/accumulate shapes.
  - `DMR_BF16_*` / `DMR_F16_*` for bf16/f16 families.
  - `DMR_NEG_*` add sign-mode suffix families (`PP`, `PN`, `NP`, `NN`) by XOR-transforming opcode fragments.
- Prefixed MMA forms carry extra masks in the prefix (`XMSK`, `YMSK`, `PMSK`), using `PI<1, ...>` classes and specific bit allocations.

Dependencies/integration:
- Depends heavily on register classes specific to MMA and paired VSX: `dmr`, `dmrp`, `dmrrowp`, `wacc`, `wacc_hi`, `vsrprc`, `vsrc`.
- Uses `RegConstraint` for tied operands and early-clobber semantics, which is important for correct accumulator update behavior.
- Patterns connect PPC intrinsics such as `int_ppc_mma_dmxvi8gerx4*`, `int_ppc_dmsha2hash`, `int_ppc_dmxxshapad` to concrete instructions.
- Predicate gating is strict: nearly everything requires `[MMA, IsISAFuture]`, with masked prefixed variants additionally requiring `PrefixInstrs`.

Risks:
- Opcode-family generation is compact but opaque: the `!or`/`!xor` transformations encode semantic variants in bit patterns, so maintenance mistakes can replicate across whole instruction families.
- Early-clobber/tied-operand correctness is critical; these ops accumulate into large logical registers and are easy to mis-specify.
- Prefix masks are semantically meaningful and encoded across split prefix/main instruction words; decoding/printing bugs here would be subtle.
- The custom SDNodes (`PPCInst512*`, `PPCInst256`) are backend contracts rather than generic IR operations, so changes ripple into instruction selection and legalization.

Study notes:
- Start with the concrete extract/insert ops: `DMXXEXTFDMR512`, `DMXXINSTDMR512`, `DMXXEXTFDMR256`, `DMXXINSTDMR256`.
- Then study one multiclass expansion family end-to-end, e.g. `DMXVBF16GERX2` and its `PP/PN/NP/NN` plus prefixed `PM...` forms.
- The alias block is small but useful for understanding intended cryptographic semantics of the generic hash/pad instructions.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrHTM.td`
Purpose: defines PowerPC Hardware Transactional Memory instructions, builtins/intrinsic lowering, pseudos requiring custom insertion, and a few user-facing aliases.

Important symbols/configuration:
- `HTM_get_imm` is an `SDNodeXForm` helper that converts immediate SDNodes to `i32` immediates for instruction operands.
- `TCHECK_RET` and `TBEGIN_RET` are `PPCCustomInserterPseudo`s with `hasSideEffects = 1`; they indicate custom lowering rather than direct encodings.
- Real HTM instructions live under `let Predicates = [HasHTM]`: `TBEGIN`, `TEND`, `TABORT*`, `TSR`, `TRECLAIM`, `TRECHKPT`, `TCHECK`.
- Most transactional ops define `Defs = [CR0]` or use record-form classes because architecturally they report pre-instruction transaction state via CR0.
- Builtin patterns lower `int_ppc_*` intrinsics to instructions, SPR accesses (`MFSPR8`/`MTSPR8` for `TEXASR`, `TFHAR`, `TFIAR`), and extended mnemonics.

Dependencies/integration:
- Reuses HTM-specific encoding classes from `PPCInstrFormats.td`: `XForm_htm0/1/2/3`, plus generic `XForm_base_r3xo`.
- Uses `PPCCustomInserterPseudo`, so some semantics are implemented later in custom inserter code, not visible here.
- SelectionDAG patterns include a notable semantic adjustment: `int_ppc_tbegin` becomes `XORI (TBEGIN_RET ...), 1` to invert the EQ bit and match builtin return-value conventions.
- `int_ppc_ttest` is lowered through `TABORTWCI 0, (LI 0), 0` wrapped in `INSERT_SUBREG`, showing an intentionally indirect encoding choice.

Risks:
- CR0 semantics are subtle: almost all HTM instructions expose old transaction-state bits, and `tbegin.` additionally uses EQ for success/failure; lowering must preserve that exact contract.
- The pseudo/custom-inserter boundary means behavior cannot be fully understood from this file alone; `TBEGIN_RET` and `TCHECK_RET` are placeholders for later expansion.
- Some operands are immediates encoded in GPR fields (`TABORTWCI`, `TABORTDCI` use `u5imm:$RB`), so mnemonic similarity hides operand-kind differences.
- The `ttest` lowering is non-obvious and could surprise anyone expecting a dedicated instruction pattern.

Study notes:
- Read the comment block before the builtin patterns; it explains the CR0 and `tbegin` API mismatch, which is the key semantic detail in this file.
- Group the instructions by behavior: begin/end/suspend/resume, abort variants, reclaim/checkpoint/check.
- The alias section (`tend.`, `tendall.`, `tsuspend.`, `tresume.`) shows which encodings are treated as canonical extended mnemonics.
