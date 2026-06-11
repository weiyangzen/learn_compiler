## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp`

This chunk is a dense middle section of PowerPC SelectionDAG lowering and DAG-combine logic. It handles custom lowering dispatch, result replacement during type legalization, pseudo-instruction expansion into machine control flow, atomic lowering, stack probing, vector combines, inline asm constraints, and target cost/legalization hooks.

Important visible symbols and responsibilities:

- `PPCTargetLowering::LowerOperation` dispatches many custom-lowered DAG opcodes: calls, addresses, TLS, varargs, stack ops, EH, loads/stores, FP/int conversions, vector ops, atomics, overflow ops, funnel shifts, rounding, `UCMP`, and VP load/store.
- `ReplaceNodeResults` custom type-legalizes selected nodes such as atomic loads, `READCYCLECOUNTER`, loop decrement intrinsics, `VAARG`, FP-to-int, vector truncate/scalar-to-vector, and FP extend.
- Atomic helpers:
  - `emitLoadLinked` / `emitStoreConditional` map 8/16/32/64-bit atomic operations to `lbarx/lharx/lwarx/ldarx` and `stbcx/sthcx/stwcx/stdcx` intrinsics.
  - `EmitAtomicBinary` emits hardware load-reserve/store-conditional loops.
  - `EmitPartwordAtomicBinary` emulates byte/halfword atomics with word-granularity `lwarx/stwcx` when partword atomics are unavailable.
  - `emitAtomicCmpSwapHardware` and `emitAtomicCmpSwapSoftware` split compare-and-swap into hardware-supported and word-emulated paths.
- `emitSelect` expands PPC select pseudos either to `ISEL` when available or to branch/PHI control flow.
- EH and stack support:
  - `emitEHSjLjSetJmp` / `emitEHSjLjLongJmp` lower SJLJ pseudo-instructions, saving/restoring LR, SP, BP, TOC, and frame-related state.
  - `hasInlineStackProbe`, `getStackProbeSize`, and `emitProbedAlloca` implement dynamic alloca stack probing with generated test/block/tail MBBs.
- `EmitInstrWithCustomInserter` is the central pseudo-expansion dispatcher for stackmaps, patchpoints, SJLJ, time-base reads, atomics, rounding-mode/FPSCR pseudos, transactional memory return pseudos, probed alloca, quadword splitting, and LQ/STQ pseudos.
- DAG combine logic includes optimizations for:
  - reciprocal/sqrt estimates;
  - consecutive load/store recognition;
  - boolean trunc/extend promotion between CR bits and GPRs;
  - `SETCC` rewrites, including subtraction-based unsigned compares, `xori` forms, i128 load equality to `vcmpequb.p`, and `sext(setcc x,0,eq)` to carry-based sequences;
  - build-vector combines for FP-to-int vectors, consecutive loads, vector sign-extend extracts, Power10 `LXVRZX`, and special constant patterns using `LXVKQ`/`XXSPLTIB`/`VSRQ`;
  - little-endian VSX load/store swaps;
  - byte-swap load/store formation;
  - vector reverse memory operations;
  - branch-on-vector-predicate and branch-on-store-conditional forms.
- Inline asm support covers constraint classification, weights, register-class selection, immediate constraint lowering, target intrinsic operand collection, and special handling for VSX/FPR/CR/LR constraints.

Key dependencies visible in the chunk:

- LLVM SelectionDAG classes: `SelectionDAG`, `SDValue`, `SDNode`, `LoadSDNode`, `StoreSDNode`, `MemSDNode`, `ShuffleVectorSDNode`, `DAGCombinerInfo`.
- Machine code infrastructure: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineFrameInfo`, `MachineMemOperand`, `BuildMI`.
- PowerPC-specific namespaces and tables: `PPC`, `PPCISD`, `PPCInstrInfo`, `PPCSubtarget`, `PPCRegisterInfo`, generated `PPCGenAsmMatcher.inc`.
- LLVM intrinsics: many `Intrinsic::ppc_*` atomics, Altivec, VSX, transactional-memory, trap, and test-data-class intrinsics.
- Subtarget feature gates are central: `isPPC64`, `isLittleEndian`, `hasAltivec`, `hasVSX`, `hasP8Vector`, `hasP9Vector`, `hasP9Altivec`, `isISA3_1`, `hasPartwordAtomics`, `hasISEL`, `hasDirectMove`, `needsSwapsForVSXMemOps`, ABI checks, and CPU directive checks.

Integration role:

- This file is a bridge between target-independent IR/DAG operations and PowerPC-specific instruction selection behavior.
- It creates target DAG nodes such as `PPCISD::ADDC`, `SUBE`, `LXVD2X`, `STXVD2X`, `VCMP_rec`, `STORE_COND`, `LOAD_VEC_BE`, `STORE_VEC_BE`, `LXVRZX`, and machine opcodes such as `PPC::BCC`, `LWARX`, `STWCX`, `ISEL`-selected pseudos, and FPSCR operations.
- It also creates or rewrites machine CFG directly for pseudos whose semantics require loops, branches, PHIs, or special register side effects.

Risks and correctness hot spots:

- PPC64 carry behavior is explicitly sensitive to upper 32 bits; several combines zero-extend to i64 before using carry-producing ops.
- Atomic emulation depends on exact byte/halfword masking, shifting, endianness handling, and aligned word address calculation.
- Store-conditional branch combines must preserve chain/glue and memory ordering.
- Little-endian VSX lowering requires swaps and careful mem-intrinsic operand selection; using wrong base operand for intrinsics would miscompile.
- `MachineMemOperand` cloning/rebuilding matters, especially where range metadata is stripped for vectorized i128 compares.
- DAG RAUW patterns use handles/worklists because CSE may delete nodes during combines.
- FPSCR-related pseudos mutate rounding mode; saving/restoring and `NoFPExcept` propagation are correctness-sensitive.
- SJLJ lowering uses a non-libc-compatible buffer layout visible in comments; offsets must match paired setjmp/longjmp lowering.
- Inline asm register constraints include ABI-specific warnings and special register name handling; incorrect class selection can produce invalid assembly.

Study notes:

- Read this chunk as three layers: DAG lowering dispatch, machine pseudo expansion, then DAG-combine profitability/canonicalization.
- Many transformations are feature-gated; understanding `PPCSubtarget` predicates is essential before judging whether a combine is valid.
- The atomics code is the best example of how target lowering expands a single pseudo into explicit MBB loops.
- The vector code is highly endian-sensitive; always track whether values are memory order, vector lane order, or register bit order.
- The combines often trade generic canonical forms for PPC-specific instructions, so legality, profitability, and post-legalization timing are as important as semantic equivalence.
