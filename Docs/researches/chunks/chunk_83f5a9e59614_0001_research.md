# Chunk Research: chunk_83f5a9e59614_0001

Source: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`
Line range: 1-7803

## Scope

This chunk covers the beginning of Valgrind VEX's AMD64 guest-to-IR translator. It includes file-level notes and limitations, global translator state, local IR-construction helpers, prefix/escape/register/addressing helpers, integer ALU/group decoders, string/REP helpers, x87 floating-point translation, and the beginning of MMX translation.

The chunk starts at the file banner and ends inside `dis_MMX()`, specifically while handling the `PUNPCKH*` MMX switch cases. The top-level instruction decoder, later SSE/AVX/system instruction handlers, the end of `dis_MMX()`, and the public basic-block translation entry points are outside this chunk.

## APIs And Data Structures

- File-global translator context:
  - `host_endness` records host endianness for sub-register and vector lane accesses.
  - `guest_code`, `guest_RIP_bbstart`, and `guest_RIP_curr_instr` describe the current guest byte stream and RIP.
  - `irsb` is the active output IR superblock.
  - `guest_RIP_next_assumed` and `guest_RIP_next_mustcheck` track guessed next-RIP values for RIP-relative addressing.
- IR construction helpers wrap VEX APIs: `newTemp()`, `stmt()`, `assign()`, `unop()`, `binop()`, `triop()`, `mkexpr()`, integer/vector constants, `storeLE()`, `loadLE()`, `mkSizedOp()`, `doScalarWidening()`, and `putGuarded()`.
- Guest-state offset macros map `VexGuestAMD64State` fields for integer registers, `RIP`, segment base constants, flag thunk fields, x87 state, SSE rounding, YMM registers, emulation notes, client-request fields, and no-redirection address.
- Instruction-byte helpers read little-endian immediates/displacements from `guest_code`, sign-extend them, map byte sizes to `IRType`, and construct size masks.
- `Prefix` is a bitmask summary of AMD64 prefixes, including ASO, `0x66`, REX bits, LOCK, F2/F3, segment overrides, VEX, VEX.L, and inverted VEX.vvvv. Helpers validate and query these bits.
- `Escape` enumerates opcode-map escapes `ESC_NONE`, `ESC_0F`, `ESC_0F38`, and `ESC_0F3A`; use sites are later in the file.
- Integer register APIs decode AMD64 register names, offsets, reads, and writes for RAX/RDX special cases, G/E ModRM fields, REX.B/REX.R/REX.X extensions, VEX.vvvv, and high-byte irregular registers `%ah/%ch/%dh/%bh`.
- Vector register helpers access XMM/YMM whole registers and 16/32/64/128-bit lanes by guest-state offsets. `putYMMRegLoAndZU()` writes a low XMM-sized value and zeroes the upper YMM lane.
- `casLE()` emits an IR-level little-endian compare-and-swap and a side exit back to `guest_RIP_curr_instr` on failure.
- Flag helpers build and consume VEX's AMD64 lazy-flag thunk in `CC_OP`, `CC_DEP1`, `CC_DEP2`, and `CC_NDEP`, including C calls to `amd64g_calculate_rflags_all`, `amd64g_calculate_condition`, and `amd64g_calculate_rflags_c`.
- Decoder helpers in this chunk include:
  - ALU/move/sign-extension helpers: `dis_op2_E_G()`, `dis_op2_G_E()`, `dis_mov_E_G()`, `dis_mov_G_E()`, `dis_op_imm_A()`, `dis_movx_E_G()`.
  - Arithmetic group helpers: `dis_Grp1()`, `dis_Grp2()`, `dis_Grp3()`, `dis_Grp4()`, `dis_Grp5()`, `dis_Grp8_Imm()`.
  - Multiply/divide helpers: `codegen_div()`, `codegen_mulL_A_D()`, `dis_mul_E_G()`, `dis_imul_I_E_G()`.
  - Bit-count helpers: `gen_POPCOUNT()`, `gen_LZCNT()`, `gen_TZCNT()`.
  - String/REP helpers: `dis_MOVS()`, `dis_LODS()`, `dis_STOS()`, `dis_CMPS()`, `dis_SCAS()`, `dis_string_op()`, and `dis_REP_op()`.
  - x87 entry: `dis_FPU()`.
  - MMX entry and helpers: `do_MMX_preamble()`, `do_EMMS_preamble()`, `getMMXReg()`, `putMMXReg()`, `dis_MMXop_regmem_to_reg()`, `dis_MMX_shiftG_byE()`, `dis_MMX_shiftE_imm()`, and the visible beginning of `dis_MMX()`.

## Control Flow

The visible helpers are lower-level building blocks called by later top-level decoder logic. Most functions receive a byte-stream `delta`, decode ModRM/SIB/immediates, emit VEX IR statements into `irsb`, print disassembly under `VEX_TRACE_FE`, and return the advanced `delta` or set a decode-ok flag.

Address decoding flows through `disAMode()` and `disAVSIBMode()`. `disAMode()` classifies ModRM/SIB forms, handles base/index/scale/displacement, implements RIP-relative addressing by recording a next-RIP guess for later validation, applies address-size override truncation, and applies FS/GS base additions when the ABI says those bases are constant. `lengthAMode()` mirrors the address-mode length calculation for callers that need to find immediates after an address.

Integer binary operation helpers split on whether the E operand is a register or memory. Register destinations use `putIReg*()`; memory destinations use `storeLE()` or, with LOCK, `casLE()` retry side exits. Carrying operations route through `helper_ADC()` or `helper_SBB()`, and ADCX/ADOX route through `helper_ADCX_ADOX()`. Logic and arithmetic update the lazy flag thunk rather than eagerly materializing all flags.

Group decoders use the ModRM `/reg` field:

- Group 1 translates immediate ADD/OR/ADC/SBB/AND/SUB/XOR/CMP to register or memory destinations.
- Group 2 translates shifts, rotates, and rotate-through-carry. Regular shifts widen to 64-bit IR to keep shift amounts within IR-defined ranges; RCL/RCR call helper functions twice, once for value and once for flags.
- Group 3 translates TEST, NOT, NEG, MUL, IMUL, DIV, and IDIV.
- Group 4 handles byte INC/DEC.
- Group 5 handles word/qword INC/DEC, indirect CALL/JMP, and PUSH. CALL/JMP update `DisResult`, write `RIP`, and emit stack red-zone `AbiHint` for calls.
- Group 8 handles immediate BT/BTS/BTR/BTC, including LOCKed memory CAS for modifying forms and C flag update by copying old flags plus the selected bit.

String operations compute increments from `DFLAG` and operand size, use RCX or ECX under ASO in REP forms, emit a zero-count exit to the next instruction, decrement the count, run one string operation, and then either loop to the same RIP or exit based on condition-code evaluation for REPE/REPNE-style operations.

`dis_FPU()` dispatches x87 opcodes `0xD8` through `0xDF`, using `first_opcode` and ModRM to choose memory versus register-stack forms. It emits arithmetic, comparisons, loads/stores, stack push/pop, conditional moves, transcendental functions, x87 environment/control/status save-restore helpers, 80-bit load/store helpers, and integer conversion paths. Decode failure sets `*decode_ok = False` and returns the current delta.

The visible `dis_MMX()` starts by calling `do_MMX_preamble()` for all MMX instructions it handles, then switches on the MMX opcode after the `0F` escape. This chunk covers MOVD/MOVQ, packed add/sub/saturating add/sub, multiply, PMADDWD, comparisons, and pack instructions; it ends mid-switch before the rest of MMX handling.

## State And Invariants

- The translator is explicitly stateful and not multi-thread safe: helpers depend on file-static `irsb`, guest byte pointers, current RIP, host endianness, and RIP-relative checking state.
- Most sub-register and vector lane offset helpers assert `host_endness == VexEndnessLE`; the code assumes little-endian guest-state layout for partial writes and lane extraction.
- 32-bit integer register writes zero-extend to the containing 64-bit guest register, while 8- and 16-bit writes update sub-register offsets without zeroing the whole register.
- High-byte 8-bit registers are only available when no REX prefix is present and the low 3-bit register encoding is 4 through 7.
- `Prefix` values must carry the `PFX_EMPTY` high-byte marker. The code assumes at most one segment override, no simultaneous F2 and F3 on well-formed prefixes, and zero REX extension bits when REX is absent.
- LOCKed memory read-modify-write helpers rely on `casLE()` and retry by exiting to `guest_RIP_curr_instr`. The file header notes the retry jump currently uses `Ijk_Boring`, even though `Ijk_NoRedir` would be semantically cleaner.
- Lazy flag state must be written consistently as 64-bit values to `OFFB_CC_*`. The file TODO calls out that this is not systematically checked.
- x87 stack state uses `FTOP` plus `FPREG[8]` and `FPTAG[8]`; nonzero tags mean non-empty. Many reads return QNaN for empty registers, and `put_ST()` writes QNaN on stack overflow-like writes to already-full slots.
- MMX registers alias the low 64 bits of `FPREG[0..7]`; MMX instructions set x87 tags valid and `FTOP` to zero, while EMMS sets all tags empty and `FTOP` to zero.
- Dirty helpers declare memory and guest-state effects through `IRDirty` fields so VEX can track side effects.

## Dependencies

- Public VEX headers provide basic types, IR constructors/types, guest AMD64 state layout, `IRSB`, `IRTemp`, `IRExpr`, `IRStmt`, `IRDirty`, `DisResult`, and jump kinds.
- `main_util.h` and `main_globals.h` provide assertions, tracing flags, printing, zeroing, and panic utilities used throughout.
- `guest_generic_bb_to_IR.h` supplies common guest-to-IR interfaces including `DisResult`.
- `guest_generic_x87.h` and `guest_amd64_defs.h` supply AMD64/x87 helper declarations, condition-code constants, flag masks/shifts, emulation-note types, and helper functions.
- `guest_generic_sse.h` is included inside the IR helper section and likely contributes generic SSE translation helpers/macros used later in the same translation unit.
- Clean helper calls in this chunk include flag evaluators, RCL/RCR calculators, `amd64g_check_fldcw`, `amd64g_create_fpucw`, `amd64g_calculate_FXAM`, `x86amd64g_calculate_FXTRACT`, `amd64g_calculate_mmx_pmaddwd`, and `amd64g_calculate_mmx_psadbw`.
- Dirty helper calls include FINIT, FLDENV/FSTENV, FRSTOR/FNSAVE variants, 80-bit float load/store, and other x87 state/environment operations.
- ABI behavior depends on `VexAbiInfo`, especially stack red-zone size and whether FS/GS are assumed constant.

## Risks

- The chunk contains many architecture corner cases encoded manually: REX high-byte interactions, ASO behavior, RIP-relative next-RIP guesses, SIB special cases for RSP/RBP/R12/R13, and operand-size overrides. Small changes can silently corrupt address or register selection.
- FS/GS segment override handling is only implemented when `VexAbiInfo` allows constant FS/GS bases; otherwise translation panics as unimplemented. Other segment overrides are ignored in 64-bit mode.
- RIP-relative addressing depends on a later top-level check of `guest_RIP_next_assumed`; this chunk sets the expectation but does not contain the validation.
- LOCK retry exits use `Ijk_Boring` by design debt documented in the file header, so instrumentation redirection could affect retry semantics.
- x87 behavior is deliberately approximate. The file-level TODO and inline comments mention 64-bit arithmetic only, incomplete exception behavior, fake/default rounding in many operations, C1 handling forced to zero in comparisons, and COMIP/UCOMIP conflation.
- Some x87 environment helpers for `have66(pfx)` variants appear to pass different helper arguments than the non-66 variants; correctness depends on helper signatures outside this chunk.
- Integer divide uses VEX div/mod ops but this chunk does not show explicit divide-error exception modeling.
- REP translation assumes the instruction is the last one in the basic block and emits explicit loop/exit jumps. Correctness depends on the top-level decoder enforcing that shape.
- MMX handling is incomplete at the chunk boundary. The visible `dis_MMX()` switch has no closing decode-failure path or return in this chunk.
- Many helper functions return `delta` on decode failure after partially reading bytes but before top-level recovery is visible, so consumers must honor the decode-ok flag.

## Unresolved Cross-Chunk References

- The top-level prefix scanner, escape decoder, instruction dispatch, `bbToIR_AMD64` entry point, and validation of `guest_RIP_next_mustcheck` are outside this chunk.
- `dis_MMX()` continues after line 7803 with the rest of MMX switch cases, its `mmx_decode_failure` label, final `decode_ok` handling, and return path.
- SSE, AVX, VEX-encoded instruction handling, system instructions, special Valgrind instruction preamble handling, and final exported translator functions are later in the file.
- Helper implementations declared in `guest_amd64_defs.h` and used through C calls or dirty helpers live in other source files, especially AMD64 helper code.
- The full semantics of `DisResult`, block-chaining decisions, instruction-boundary constraints for REP, and emulation-warning dispatch depend on code outside this chunk.
