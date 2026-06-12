# Chunk Research: chunk_d856eaccbca4_0001

Source: `sources/valgrind/VEX/priv/guest_s390_toIR.c`
Line range: 1-9393

## Scope

This chunk covers the beginning of the s390x guest-to-IR translator through the integer subtract-with-borrow family. It includes file-level state, instruction-field extractors, IR construction helpers, condition-code thunk helpers, guest register accessors, vector register utility routines, rounding-mode helpers, instruction-format dispatch wrappers, and many scalar integer/control-flow opcode IR generators from `s390_irgen_AR` through the start of `s390_irgen_SLBG`. The main decode tables, top-level translator entry point, later integer instructions, floating-point/vector opcode generators, string/storage helpers, and special-instruction decoding are outside this line range.

## APIs And Entry Points Visible In This Chunk

- Forward declarations: `s390_decode_and_irgen`, `s390_irgen_xonc`, and `s390_irgen_CLC_EX` are declared but not defined in this chunk.
- IR construction API: `stmt`, `newTemp`, `mkexpr`, `mkaddr_expr`, `assign`, `put_IA`, `mktemp`, `unop`, `binop`, `triop`, `qop`, `mkU8`, `mkU16`, `mkU32`, `mkU64`, `mkV128`, `mkF32i`, `mkF64i`, `mkite`, `store`, and `load`.
- Block termination/control helpers: `call_function`, `return_from_function`, `if_condition_goto_computed`, `if_condition_goto`, `always_goto`, `system_call`, `extension`, `iterate_if`, `iterate`, `next_insn_if`, `restart_if`, `yield_if`, `s390_insn_assert`, and `is_specification_exception`.
- Condition-code API: `s390_cc_thunk_fill`, `s390_cc_widen`, thunk writers for one/two/three integer operands and floating/decimal operands, `s390_cc_set`, `s390_cc_set_val`, `s390_call_calculate_cc`, `s390_call_calculate_icc`, and `s390_call_calculate_cond`.
- Guest state access API: accessors for access registers, FPR/DPR pairs, GPR subfields, `guest_counter`, `guest_fpc`, and VR subfields. These hide `S390X_GUEST_OFFSET` layout details and enforce IR type assertions on writes.
- Vector utility API: helpers for `V128` lane type selection, lane fill/unpack, comparisons, arithmetic, multiply/widen/high multiply, carry calculation, indexed VR loads/stores, RXB-based VR index extension, partial vector load/store with length, and block-boundary counts.
- Instruction-format wrappers: `s390_format_*` routines decode operands/addressing for RIS/RRS/RS/RSY/RX/RXY/S/SI/SS/SIL and many vector formats, then call per-opcode `irgen` callbacks.
- Opcode IR generators: many `s390_irgen_*` functions for add, logical, branches, compare/compare-and-branch/trap, access register copy, loads, stores, atomics, multiply, OR/XOR/AND, prefetch no-ops, PFPO, rotate/insert, shifts, and signed/unsigned subtract.

## Control Flow

The chunk is structured as a library used by later decode logic. Format handlers compute operands and call opcode-specific IR generators; opcode generators emit VEX IR into global `irsb`.

Most normal arithmetic/logical instructions follow this pattern:

1. Allocate temps with `newTemp`.
2. Read operands from guest state or memory using `get_*` and `load`.
3. Build an IR expression using VEX `IROp` operations.
4. Update the condition-code thunk when the s390 instruction sets CC.
5. Write the result back with `put_*` or `store`.

Control-transfer helpers update `guest_IA` and `dis_res` to end the IRSB. Conditional branches with known targets emit an `IRStmt_Exit` to the branch target, then set fallthrough `guest_IA` to `guest_IA_next_instr`. Conditional branches with computed targets invert the condition for a side exit to the next instruction, then put the computed target into `guest_IA` and stop the block.

The format wrappers are the bridge between decoded instruction overlays and opcode generators. They extract fields with macros or bit shifts, sign-extend extended displacements where needed, compute base/index/displacement effective addresses, perform vector-facility checks for vector formats, and pass normalized operands to callback functions.

Some opcode families have more specialized control flow:

- Conditional load/store format `s390_format_RSYcond` and `s390_irgen_LOCR`/`LOCGR` use `next_insn_if` to skip the operation when the current CC does not satisfy the mask.
- Compare-and-branch/jump helpers call `s390_call_calculate_icc` directly instead of first updating the global CC thunk.
- Compare-and-trap helpers emit `Ijk_SigFPE` exits via `s390_trap_on_condition`.
- Atomic load-and-op helpers model native atomic memory update with `IRStmt_CAS`; failed CAS exits with `Ijk_Yield` to retry later.
- Vector partial store with length uses `guest_counter` and `iterate_if` to emit one byte per iteration and restart until the capped length is complete.
- `PFPO` emits a validity-test fast path, a helper call to validate function code, then a sequence of conversion blocks each guarded by `next_insn_if(fn == code)`.

## State

File-level translator state:

- `irsb`: current IR superblock being appended to.
- `guest_IA_curr_instr`, `guest_IA_next_instr`, and `guest_IA_rel_base`: current, next, and relative-base instruction addresses.
- `dis_res`: current `DisResult`, mutated by helpers that stop the block.
- `sigill_diag`: diagnostic flag, visible here but not used in this chunk.
- `last_execute_target`: global execute-target cache initialized to `Invalid_execute_target`; only declared in this chunk.

Guest architectural state touched here:

- `guest_IA`, `guest_SYSNO`, and `guest_EMNOTE`.
- Condition-code thunk fields `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP`.
- GPRs `guest_r0` through `guest_r15`, including byte/halfword/word/doubleword views using big-endian offsets.
- Access registers `guest_a0` through `guest_a15`.
- Vector registers `guest_v0` through `guest_v31`; FPRs/DPRs are mapped onto the first doubleword/word of VRs.
- `guest_counter`, used for iterative string/vector-like operations.
- `guest_fpc`, used for binary and decimal floating-point rounding mode extraction.

Condition-code state is lazy: most instructions write an operation code plus dependencies into the thunk rather than materializing CC immediately. Branches, add-with-carry, subtract-with-borrow, and condition checks call `s390_calculate_cc` or `s390_calculate_cond` C helpers through VEX CCalls.

## Dependencies

Internal headers supply core types and helper declarations:

- `libvex_basictypes.h`, `libvex_ir.h`, and `libvex_emnote.h` for VEX IR types, statements, expressions, jump kinds, and emulation notes.
- `libvex_s390x_common.h` and `guest_s390_defs.h` for s390 guest state layout and translator prototypes.
- `guest_generic_bb_to_IR.h` for `DisResult`.
- `s390_defs.h` for rounding-mode and PFPO constants.
- `host_s390_defs.h` for `s390_host_has_vx`.
- `main_util.h` and `main_globals.h` for assertions, panics, tracing globals.

Runtime/helper dependencies visible but defined elsewhere include:

- `s390_calculate_cc` and `s390_calculate_cond`, called by condition-code CCalls.
- `s390_do_pfpo`, called to validate/test PFPO function support.
- VEX IR builders such as `addStmtToIRSB`, `newIRTemp`, `IRStmt_*`, `IRExpr_*`, `IRConst_*`, `mkIRExprCCall`, `mkIRExprVec_*`, `mkIRCAS`, `typeOfIRExpr`, and `typeOfIRTemp`.
- Numerous `IROp` operations for integer, floating, decimal, and vector computation.

## Opcode Families Covered

- Add signed/unsigned: register, memory, immediate, high-half, `*K`, add-with-carry, add logical immediate/storage variants.
- Logical AND/XOR/OR and complements: register, memory, immediate, high/low-half immediate, and `*K` three-register forms.
- Branch and call/return: `BAS*`, `BC*`, `BCR`, `BCT*`, `BXH/BXLE`, `BR*`, relative and computed targets.
- Compare: signed/unsigned register, memory, immediate, relative, branch-on-compare, jump-on-compare, compare logical under mask, compare-and-trap.
- Load/store: byte/halfword/word/doubleword sign-extended and zero-extended loads, address loads, load-and-test, load negative/positive/complement, load reversed, load/store pair, immediate moves, masked insert/store, conditional load/store.
- Atomics: load-and-add/logical families implemented through CAS loops.
- Multiply: signed and unsigned 32x32 to 64, 64x64 to 128, single-result multiply, and CC-setting multiply variants.
- Prefetch: `PFD` and `PFDRL` intentionally no-op.
- PFPO: floating/decimal conversion dispatcher with many conversions and CC thunk updates.
- Rotate/insert/shift: rotate left, rotate/select/insert selected bits, arithmetic/logical shifts including double-register variants.
- Subtract: signed/unsigned register, memory, immediate and three-register forms, ending inside subtract-logical-with-borrow.

## Risks And Edge Cases

- The requested line range ends inside `s390_irgen_SLBG`; the function has emitted the condition-code thunk but not the final destination write within this chunk. The writeback and any following opcode generators must be checked in the next chunk.
- All memory access uses `Iend_BE`; any new helper must preserve big-endian guest layout and the offset conventions used by byte/halfword accessors.
- Several instructions rely on `s390_insn_assert` to turn invalid register-pair encodings into `Ijk_NoDecode`. Callers must stop processing after this, using `is_specification_exception` where needed.
- Branch helpers mutate `dis_res`; using them inside format wrappers that expect `Dis_Continue` can create subtle block termination bugs.
- Lazy CC thunk correctness is central. Wrong signedness, width, dependency extension, or missing `NDEP` dependency can break later branches and Memcheck definedness behavior.
- Add-with-carry/subtract-with-borrow derive carry/borrow from `s390_call_calculate_cc`; this assumes the previous CC thunk still represents the architecturally preceding instruction.
- Atomic load-and-op IR intentionally approximates native behavior with a CAS loop and can expose extra memory accesses to instrumentation.
- Shift and rotate helpers commonly mask shift counts with 63 even for 32-bit operations; this reflects s390 semantics but is easy to misread as a VEX shift-width mistake.
- Vector format wrappers hard-fail with `EmFail_S390X_vx` when `s390_host_has_vx` is false. That host-feature dependency affects all vector opcodes decoded through these wrappers.
- `PFPO` is large and branchy: it validates via helper, writes GR1 as zero for modeled no-exception cases, and relies on `next_insn_if` guards after each conversion. Any missed guard would allow later conversions to overwrite earlier results.
- Masked compare/insert/store routines use local byte counters and selected GPR byte views. Off-by-one or wrong high/low-half accessor use would silently change architectural byte order.

## Unresolved Cross-Chunk References

- Definitions and callers of `s390_decode_and_irgen`, `s390_irgen_xonc`, and `s390_irgen_CLC_EX` are outside this chunk.
- The main decode tables and the top-level exported translator function are outside this chunk, so the exact mapping from opcodes/formats to these helpers is unresolved here.
- `last_execute_target` and `guest_IA_rel_base` are declared here but their update/use sites are later.
- Later scalar opcode generators, floating-point/vector opcode implementations, string/memory instructions, special-instruction handling, and final `DisResult` construction are outside this chunk.
- External helper semantics for `s390_calculate_cc`, `s390_calculate_cond`, and `s390_do_pfpo` must be read in their defining files to validate condition-code and PFPO behavior fully.
