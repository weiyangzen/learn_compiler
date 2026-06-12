# Chunk Research: chunk_16bfbd2b76f8_0004

Source: `sources/valgrind/VEX/priv/guest_mips_toIR.c`
Line range: 21109-25100

## Scope

This chunk covers the final third of the MIPS-to-VEX IR translator. It starts in the middle of `disInstr_MIPS_WRK_10()` inside the COP1 floating-point decoder, continues through COP1X and primary-opcode branch/load/store handling, contains all of `disInstr_MIPS_WRK_20()`, all of `disInstr_MIPS_WRK_30()`, the central `disInstr_MIPS_WRK()` dispatcher, and the public `disInstr_MIPS()` entry point.

The code emits VEX IR for MIPS32/MIPS64 instructions by decoding fields from `cins`, building `IRExpr` and `IRStmt` nodes, updating guest registers/FCSR/PC, and returning `DisResult` control-flow metadata. The chunk is executable translator code, not target runtime code.

## APIs

Visible functions and entry points:

- `disInstr_MIPS_WRK_20(UInt cins)` at lines 23462-24199 decodes primary opcodes whose high primary-opcode bits select the `0x20` group. It handles byte/halfword/word loads and stores plus unaligned word/doubleword store patterns.
- `disInstr_MIPS_WRK_30(UInt cins, const VexArchInfo* archinfo, const VexAbiInfo* abiinfo, DisResult* dres, IRStmt** bstmt)` at lines 24201-24735 decodes LL/SC, FPU load/store, Cavium bit branches, MIPS R6 compact jumps/branches, PC-relative R6 loads/adds, and 64-bit load/store forms.
- `disInstr_MIPS_WRK(Long delta64, const VexArchInfo* archinfo, const VexAbiInfo* abiinfo, Bool sigill_diag)` at lines 24737-25055 is the central per-instruction worker. It fetches the instruction, detects delay-slot context, recognizes Valgrind special-instruction preambles, dispatches to `disInstr_MIPS_WRK_00/10/20/30`, handles decode failure, emits delayed branch/jump PC updates, and optionally recursively decodes a delay-slot instruction.
- `disInstr_MIPS(IRSB* irsb_IN, const UChar* guest_code_IN, Long delta, Addr guest_IP, VexArch guest_arch, const VexArchInfo* archinfo, const VexAbiInfo* abiinfo, VexEndness host_endness_IN, Bool sigill_diag_IN)` at lines 25063-25096 is the exported decoder entry. It initializes file-scope decoder globals and calls `disInstr_MIPS_WRK()`.

The chunk also finishes these visible decoder arms inside `disInstr_MIPS_WRK_10()`:

- COP1 arithmetic, moves, conversions, comparisons, and MIPS R6 floating-point instructions such as `SQRT`, `ABS`, `MUL`, `DIV`, `SUB`, `ADD`, `MOV`, `NEG`, `ROUND/TRUNC/FLOOR/CEIL`, `CVT.*`, `RECIP`, `RSQRT`, `MADD/MSUBF`, `MAX/MIN/MAXA/MINA`, `RINT`, `SEL/SELEQZ/SELNEZ`, and `CLASS` at lines 21124-22854.
- COP1X indexed FPU loads/stores and multiply-add/subtract variants at lines 22860-23057.
- Branch-likely, compact branch, R6 `DAUI`, MSA dispatch, and `Special2/Special3` delegation at lines 23059-23457.

Major helper APIs used from earlier chunks include `get_opcode`, `get_rs`, `get_rt`, `get_rd`, `get_ft`, `get_function`, `get_imm`, `get_instr_index`, `getIReg`, `putIReg`, `getFReg`, `putFReg`, `getDReg`, `putDReg`, `getFCSR`, `putFCSR`, `get_IR_roundingmode`, `calculateFCSR`, `dis_branch`, `dis_branch_likely`, `dis_branch_compact`, `mips_next_insn_if`, `load`, `store`, `stmt`, `newTemp`, and the VEX IR constructors `unop`, `binop`, `triop`, `qop`, and `IRExpr_ITE`.

## Control Flow

The tail of `disInstr_MIPS_WRK_10()` is a nested primary-opcode decoder. Within the COP1 path, it first lets already-decoded comparison instructions succeed only on MIPS R6-capable targets, then switches on the floating-point `function` field. Each case validates `fmt`, emits a diagnostic `DIP`, builds IR, writes FPR/FCSR state, and either `break`s on success, calls `ILLEGAL_INSTRUCTON` for architecturally invalid combinations, or returns `-1` when the encoding is not handled by this arm. The default COP1 case delegates conditional comparisons through `dis_instr_CCondFmt(cins)` before failing.

COP1X control flow at lines 22860-23057 switches on `function`. Indexed FPU memory operations compute an address from `rs + rt`, optionally align it for unaligned doubleword operations, then load or store `F32/F64` values. COP1X arithmetic uses the old MIPS fused-style encodings but emits separate `Mul` then `Add/Sub` IR operations for `MADD/MSUB/NMADD/NMSUB`.

The remainder of `disInstr_MIPS_WRK_10()` decodes branch-likely and MIPS R6 compact branch encodings. Legacy branch-likely forms call `dis_branch_likely()` and store the returned target in `*lastn`; compact R6 forms call `dis_branch_compact()` immediately, set `dres`, and have no delay slot. Several encodings are conditional on host compile-time `__mips_isa_rev` blocks, so the compiled translator includes either legacy `DADDI` or R6 `BNEZALC/BNEC/BNVC` behavior for opcode `0x08`.

`disInstr_MIPS_WRK_20()` is a straight `switch (opcode & 0x0F)` for memory operations. Simple aligned loads/stores use `LOAD_STORE_PATTERN`; unaligned `LWL/LWR` and byte-sliced stores (`SWL`, `SWR`, `SDL`, `SDR`) branch on `mode64` and compile-time `_MIPSEL/_MIPSEB` to produce endian-specific address masks, shifts, and byte stores.

`disInstr_MIPS_WRK_30()` decodes the `0x30` group. LL/SC and LLD/SCD either emit direct `IRStmt_LLSC` operations or use a fallback compare-and-swap sequence depending on `abiinfo->guest__use_fallback_LLSC`. Cavium-specific `BBIT*` instructions are selected by `VEX_MIPS_COMP_ID(archinfo->hwcaps)`. MIPS R6 compact branches and jumps update `putPC()`/`dres` directly or emit conditional `IRStmt_Exit` to branch targets while falling through to `PC + 4`.

`disInstr_MIPS_WRK()` controls whole-instruction translation. It fetches `cins`, detects whether the current instruction is a delay slot by looking at the previous instruction and static `lastn/bstmt`, rejects branches or jumps inside a delay slot with `Ijk_SigILL`, recognizes Valgrind special preambles, dispatches by `opcode & 0x30`, and funnels decode failures through `decode_failure`. On success it emits pending branch/jump effects for delay slots, optionally recursively decodes one delay-slot instruction after a branch/jump, and stops a block if the next instruction would be a branch at the max-instruction boundary.

## State

The chunk reads and mutates guest architectural state through helper functions rather than direct structures:

- GPR state via `getIReg()` and `putIReg()`, including link register `$31`, zero register writes, load results, and LL/SC success flags.
- FPR state via `getFReg()/putFReg()` for single-precision representations and `getDReg()/putDReg()` for double-precision or raw 64-bit payloads reinterpreted as `F64`.
- FCSR through `getFCSR()`, `putFCSR()`, and `calculateFCSR()`. Conditional FP moves read condition-code bits at FCSR bit 23 for `cc == 0` or bit `24 + cc` for other condition codes.
- PC and block exit state through `putPC()`, `DisResult.whatNext`, `DisResult.jk_StopHere`, `IRStmt_Exit`, and helper jumps such as `jmp_lit32/jmp_lit64`.
- LL/SC fallback state through `putLLaddr()`, `getLLaddr()`, `putLLdata()`, `getLLdata()`, and `LLADDR_INVALID`.

Important translator-global state is initialized by `disInstr_MIPS()` at lines 25077-25090: `mode64`, `fp_mode64`, `fp_mode64_fre`, `has_msa`, `guest_code`, `irsb`, `host_endness`, and `guest_PC_curr_instr`. `disInstr_MIPS_WRK()` also uses static `IRExpr *lastn` and static `IRStmt *bstmt` to carry pending delayed jump/branch state across recursive delay-slot decoding.

The FPU paths are heavily dependent on `fp_mode64`. In 64-bit FPR mode, single-precision values are often stored widened or reinterpreted inside 64-bit FPR slots; in 32-bit FPR mode some double operations touch adjacent FPRs or are illegal. `mode64` separately controls GPR width, integer comparison width, address width, PC constants, and whether MIPS64-only operations are legal.

## Dependencies

This chunk depends on earlier file definitions for macros and helpers:

- `LOAD_STORE_PATTERN`, `LWX_SWX_PATTERN`, `LWX_SWX_PATTERN64`, and `LWX_SWX_PATTERN64_1` compute sign-extended effective addresses and aligned base addresses.
- `ILLEGAL_INSTRUCTON` writes `PC + 4`, sets `Ijk_SigILL`, and stops the block.
- `LLADDR_INVALID`, LL/SC accessors, branch helpers, field extractors, FPR/GPR accessors, and rounding/FCSR helpers are defined before this chunk.
- MSA, Special2, and Special3 decoding is delegated to `disMSAInstr_MIPS_WRK()`, `disInstr_MIPS_WRK_Special2()`, and `disInstr_MIPS_WRK_Special3()`, whose implementations are outside this range.
- VEX IR APIs and guest state layouts supply `IRTemp`, `IRExpr`, `IRStmt`, `Iop_*`, `Ijk_*`, `IRConst_*`, `VexGuestMIPS32State`, `VexGuestMIPS64State`, `IRSB`, `DisResult`, `VexArchInfo`, and `VexAbiInfo`.
- Architecture feature tests use `VEX_MIPS_CPU_HAS_MIPSR6`, `VEX_MIPS_CPU_HAS_MIPS32R2`, `VEX_MIPS_CPU_ISA_M32R6`, `VEX_MIPS_PROC_MSA`, `VEX_MIPS_COMP_ID`, `VEX_PRID_COMP_CAVIUM`, and `VEX_PRID_COMP_BROADCOM`.
- Compile-time platform macros `_MIPSEL`, `_MIPSEB`, `VGP_mips32_linux`, `VGP_mips64_linux`, `__mips__`, and `__mips_isa_rev` select emitted translator code and PC initialization.

## Risks And Edge Cases

- The chunk starts mid-COP1 comparison handling, so the setup of `fmt`, `function`, `tf`, `fd/fs/ft`, `comparison`, and the surrounding `disInstr_MIPS_WRK_10()` function signature are in the previous chunk.
- Several MIPS R6 opcodes are accepted only behind `VEX_MIPS_CPU_HAS_MIPSR6(archinfo->hwcaps)`, but some non-R6-looking subcases share opcode slots with R6 compact branches. Incorrect feature bits can turn a valid instruction into `SigILL` or allow a wrong compact-branch interpretation.
- `ILLEGAL_INSTRUCTON` always emits a 32-bit `putPC(mkU32(...))` even though this chunk calls it from MIPS64 paths. The macro is outside this chunk, but its use here is broad and should be checked against surrounding translator assumptions.
- Floating-point single/double register handling is subtle. Many single-precision operations in 64-bit FPR mode widen/reinterpret values through `F64`, while 32-bit FPR mode sometimes uses adjacent registers. Mistakes can corrupt high halves, lose NaN payload bits, or mishandle odd FPR numbers.
- Some visible code appears suspicious and needs whole-file or test confirmation: `TRUNC.W.D` in the `fp_mode64` branch uses `getFReg(fs)` with `Iop_F64toI32S` where neighboring branches use `getDReg(fs)`, and RINT's `calculateFCSR` operation labels look swapped between `.d` and `.s`.
- Unaligned load/store translation is endian-specific and manually byte-positioned. The `SDL/SDR/SWL/SWR/LWL/LWR/LDL/LDR` paths combine compile-time endianness, address masking, register byte extraction, shifts, and partial memory updates, making them high-risk for off-by-one byte placement bugs.
- The LL/SC fallback path mutates the target register before issuing `mips_next_insn_if()` and CAS logic. Correctness depends on the IR conditional exit semantics preserving the original flow and on `getLLdata()` still representing the expected memory value.
- `disInstr_MIPS_WRK()` keeps delay-slot targets in static locals. That is convenient for recursive decode, but it relies on all early exits clearing `lastn`/`bstmt` where needed and on the decoder not being re-entered concurrently with shared static state.
- `disInstr_MIPS_WRK()` sets `dres.len = 4` at `decode_success` even after some special preamble paths set `dres.len = 20`; those paths jump to `decode_success`, so the final length semantics should be verified in the merged analysis.
- The `PCREL` case has code after a sequence of `break`/`return` branches that appears only reachable for a Broadcom `RDHWR` fallback in the same `case 0x0B`. Its placement is unusual and should be checked against the full opcode decode design.

## Unresolved Cross-Chunk References

- The beginning of `disInstr_MIPS_WRK_10()` and most earlier primary-opcode groups are before line 21109.
- Helper definitions for register access, FCSR calculation, branch target construction, MSA decode, `Special2`, `Special3`, and floating-point comparison decode are outside this chunk.
- The definitions and invariants of global variables such as `mode64`, `fp_mode64`, `fp_mode64_fre`, `has_msa`, `guest_PC_curr_instr`, `guest_code`, `irsb`, and `host_endness` are outside or only partly visible.
- The top-level Valgrind/VEX contract for `DisResult.len`, `Ijk_*` jump kinds, delay-slot recursion, and special preamble handling must be confirmed from other architecture backends or earlier comments in this file.
- Tests or consumers that exercise edge cases for R6 compact branches, Cavium `BBIT*`, FPU FCSR exceptions, LL/SC fallback, and endian-specific unaligned memory operations are not visible in this chunk.
