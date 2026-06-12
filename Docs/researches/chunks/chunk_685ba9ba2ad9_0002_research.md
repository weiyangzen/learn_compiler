# Chunk Research: chunk_685ba9ba2ad9_0002

Source path: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`  
Line range: 7200-14412

## Scope And Boundary

This chunk starts inside `dis_modulo_int` and ends inside `dis_fp_pair_prefix`. The visible code is a large middle section of the PowerPC-to-VEX IR translator covering integer modulo tail cases, byte/condition/integer compare logic, integer logical/rotate/shift/load/store families, branch/trap/syscall/memory/cache control, and the beginning of floating-point and VSX load/store/arithmetic helpers.

The code is organized as static decoder helpers that take `prefix` and `theInstr` fields, validate opcode/form constraints, emit `DIP`/`pDIP` disassembly text, construct VEX IR with `assign`, `putIReg`, `putFReg`, `putVSReg`, `putGST`, `store`, `load`, and return `True` on successful translation or `False` on invalid/unhandled encodings.

## APIs And Helper Surface

Visible decoder entry points and helper APIs:

- `dis_byte_cmp(prefix, theInstr)`: decodes `cmprb` and `cmpeqb`, updating CR fields with byte-range/equality results.
- `dis_int_misc(prefix, theInstr)`: currently handles `wait` as an immediate no-op from the translator perspective.
- `dis_int_cmp(prefix, theInstr)`: decodes signed/unsigned immediate/register compares and `setb`, writing CR fields or an integer result.
- `dis_int_logic(prefix, theInstr)`: handles immediate and X-form logical operations, sign/zero extension, count leading/trailing/popcount-like operations, `cmpb`, GPR/FPR moves, and `bpermd`.
- `dis_int_parity(prefix, theInstr)`: implements `prtyd` and `prtyw`.
- `dis_int_rot(prefix, theInstr)`: implements 32-bit and 64-bit rotate/mask/insert operations, including shifted mnemonic special cases.
- `dis_int_load_ds_form_prefix`, `dis_int_load_prefix`, `dis_int_load`: load decoders for prefixed and non-prefixed integer loads, including update forms and quadword loads.
- `dis_vector_splat_imm_prefix`, `dis_vector_permute_prefix`, `dis_vector_blend_prefix`: prefixed VSX 8RR:D/XX4 helpers for immediate splat, extended permute/evaluate, and variable blend.
- `dis_int_store_ds_prefix`, `dis_int_store_prefix`, `dis_int_store`: store decoders for prefixed and non-prefixed integer stores, including D/DS/X forms and quadword stores.
- `dis_int_ldst_mult`, `generate_lsw_sequence`, `generate_stsw_sequence`, `dis_int_ldst_str`: multiple and string load/store helpers, including early-exit sequences for byte counts.
- `branch_ctr_ok`, `branch_cond_ok`, `dis_branch`, `dis_pc_relative`: branch-condition helpers and branch/addpcis decoders.
- `dis_cond_logic`, `dis_set_bool_condition`: CR logical operations and CR-bit-to-GPR boolean materialization.
- `do_trap`, `dis_trapi`, `dis_trap`: trap condition construction and immediate/register trap decoders.
- `dis_syslink`: `sc`/`scv` handling and syscall stop setup.
- `dis_memsync`: barriers, load-reserve/store-conditional operations, and reservation-related load/store patterns.
- `dis_int_shift`, `gen_byterev32`, `gen_byterev16`, `dis_int_ldst_rev`: shift and byte-reversed load/store helpers.
- `dis_proc_ctl`: CR/XER/SPR/TBR moves, VSX/GPR transfer helpers, and dirty helper calls for time base reads.
- `dis_cache_manage`: cache hint/block-clear/invalidate decoders and I-cache invalidation stop setup.
- Floating-point helper APIs: `set_round_to_Oddmode`, `get_IR_roundingmode`, `get_IR_roundingmode_DFP`, `Check_NaN`, `Complement_non_NaN`.
- Floating-point decoders: `dis_fp_load_prefix`, `dis_fp_load`, `dis_fp_store_prefix`, `dis_fp_store`, `dis_fp_arith`, `dis_fp_multadd`, `do_fp_tsqrt`, `_do_fp_tdiv`, `do_fp_tdiv`, `dis_fp_tests`, `dis_fp_cmp`, `dis_fp_round`.
- Partial `dis_fp_pair_prefix`: visible cases cover VSX pair/scalar/vector prefixed loads and stores up to the beginning of `pstxv0`/`pstxv1`.

These APIs depend on translator-wide helpers and globals defined outside the chunk, including field extractors (`ifieldOPC`, `IFIELD`, `ifieldReg*`), EA builders (`ea_rAor0_simm`, `ea_rAor0_idxd`, `calculate_prefix_EA`), state accessors (`getIReg`, `putIReg`, `getGST`, `putGST`, CR/XER/FPSCR helpers), VEX IR constructors (`mkexpr`, `binop`, `unop`, `triop`, `qop`, `load`, `store`, `stmt`), target mode globals (`mode64`, `host_endness`, `guest_CIA_curr_instr`), and ABI/arch callbacks (`VexAbiInfo`, `VexArchInfo`, dirty helpers).

## Control Flow

Most decoders follow the same shape:

1. Extract opcode fields and register/immediate operands from `theInstr`.
2. Derive `ty` from `mode64` and allocate IR temporaries.
3. Reject prefixed encodings via `PREFIX_CHECK` unless the helper is explicitly for prefixed forms.
4. Validate reserved bits, opcode forms, mode constraints, and update-form hazards.
5. Switch on primary opcode and then secondary opcode/form bits.
6. Emit IR side effects to guest registers, CR/XER/FPSCR/special registers, memory, or the current disassembly result.
7. Return `True`; invalid forms print a diagnostic and return `False`.

Important departures from the pattern:

- Some instructions return early after writing their destination (`cnttzw`, `cnttzd`, popcount cases, GPR/FPR move cases, prefixed vector helpers).
- Branch, trap, syscall, and cache invalidation helpers mutate `DisResult` and may force `Dis_StopHere`.
- String load/store generation emits repeated conditional `IRStmt_Exit` statements to model byte-count-dependent early exit.
- Store-conditional helpers use `stmt_load(resSC, address, value)` to model conditional store success and update CR0.
- Prefixed helpers share code paths with non-prefixed word forms by forcing or remapping opcode bits in some cases.

## State And Side Effects

Guest integer state is updated through `putIReg`; floating-point state through `putFReg`; VSX/vector state through `putVSReg`; special registers through `putGST` and narrower helpers for CR, XER, LR, CTR, FPSCR-derived fields, and cache-management metadata.

Memory side effects include ordinary loads/stores, endian-sensitive quadword/vector sequences, update-form address writeback, byte-reversed loads/stores, string/multiple load/store loops, cache block zeroing, load-reserve/store-conditional modeling, and I-cache invalidation markers.

Condition and exception-related state is partial by design:

- Integer compares update CR field bits and SO.
- Record-form integer logical/rotate/shift operations update CR0.
- Arithmetic right shifts update XER CA and optionally CA32 for ISA 3.0 handling.
- Store-conditionals update CR0 EQ and SO as success/failure.
- Floating-point record-form operations clear CR1, but many comments explicitly say FPRF/exception flag setting is not fully implemented.
- Traps emit `Ijk_SigTRAP` exits.
- Syscalls set a syscall flag and stop with `Ijk_Sys_syscall`.

## Dependencies And Integration Signals

The chunk relies on the larger PPC translator dispatch to call these helpers only for appropriate opcode families and to pass feature gates such as `allow_isa_3_0`, `allow_isa_3_1`, `allow_scv`, and arch information. Several visible helpers still perform their own feature/mode checks, especially for 64-bit-only operations and ISA 3.0/3.1 variants.

Endian behavior is a recurring dependency. Quadword integer load/store, reserve/conditional quadword operations, VSX vector load/store, and prefixed VSX pair operations branch on `host_endness` and sometimes intentionally differ between word and prefixed forms.

Dirty helper integration appears in time-base reads via `ppcg_dirtyhelper_MFTB` and a PPC32 SPR helper. Branch and syscall helpers integrate with ABI hooks for red-zone hints and syscall convention flags.

## Risks And Notable Edge Cases

- The chunk starts after the beginning of `dis_modulo_int`; earlier modulo cases, setup variables, and outer switch context are outside this report. Visible signed modulo code deliberately computes the divide even after constructing masks for undefined divisor cases, which relies on VEX/backend behavior and existing Valgrind expectations.
- Some visible comments call out incomplete architectural behavior: `lq` XER changes are not implemented, FPRF updates are mostly FIXME, floating-point exception status is simplified, and VSX/GPR move resource availability is not modeled.
- Several update-form loads/stores reject architecturally invalid `rA == 0` or destination/source overlap cases, but comments note string load instructions do not fully reject all RA-in-load-range hazards.
- Memory-reservation modeling is approximate: comments state Valgrind relies on single-thread scheduling and cancels reservations on scheduler switches rather than fully tracking all intervening stores.
- Cache management mostly treats hints/flushes as no-ops except `dcbz`/`dcbzl` memory clearing and `icbi` invalidation. Some L-field validation was relaxed to match hardware behavior.
- `dis_vector_permute_prefix` has a guard `if ((opc1 != 0x22) && (opc2 != 0)) return False;`; because this uses `&&`, encodings with `opc1 == 0x22` and unsupported `opc2` flow to the switch and are rejected there, while encodings with `opc2 == 0` but non-`0x22` primary opcode also enter. This may be intentional for form matching elsewhere, but it is a local correctness point worth cross-checking against the dispatcher.
- `dis_fp_round` returns `True` for `opc1 == 0x3B` with unrecognized `opc2` after checking only `fcfids`/`fcfidus`; that means some non-matching primary-opcode-`0x3B` forms could be treated as decoded no-ops if dispatch can reach this helper.
- `dis_fp_pair_prefix` is cut off at line 14412 while handling `pstxv0`/`pstxv1`; writeback/store behavior for that case and the function's closing validation are outside this chunk.

## Unresolved Cross-Chunk References

- `dis_modulo_int` begins before line 7200. The visible first lines are the tail of a previous modulo case before `moduw`; the report cannot verify that function's full opcode dispatch, temporary declarations, or final shared writeback path except where visible.
- The main decoder dispatch table is outside this chunk, so the exact call ordering and feature-gate preconditions for these helpers must be verified in another chunk.
- Core helpers/macros such as `PREFIX_CHECK`, `PrefixType`, `prefix_instruction`, `calculate_prefix_EA`, `MASK32`, `MASK64`, `ROTL`, `gen_POPCOUNT`, CR/XER/FPSCR helpers, `stmt_load`, `make_redzone_AbiHint`, and floating-point classification helpers are referenced but defined outside this chunk.
- `dis_fp_pair_prefix` continues after line 14412. The visible `pstxv0`/`pstxv1` case has initialized operands and EA calculation but has not yet performed the stores or returned.
- Subsequent floating-point, VSX, and dispatcher-level logic after this chunk likely completes the FP-pair helper family and should be merged with this report before producing the final per-file research document.
