## `sources/binutils-gdb/sim/aarch64/simulator.c` (chunk 1/2)

- **Purpose:** Core execute/decode implementation for the AArch64 simulator backend. This visible chunk is the instruction-semantic layer: it decodes fields from the current 32-bit instruction, reads/writes simulated GPR/FP/SIMD state, accesses simulated memory, updates CPSR/FPSR, and halts on unallocated or unimplemented encodings.

- **Important symbols/configuration:**
  - `INSTR(HIGH, LOW)` is the dominant bitfield extractor over `aarch64_get_instr(cpu)`.
  - `NO_SP` / `SP_OK` encode whether register accessors may treat register 31 as stack pointer.
  - `HALT_UNALLOC`, `HALT_NYI`, `NYI_assert(...)` centralize illegal/unimplemented-instruction behavior via `sim_engine_halt(...)` and tracing.
  - `expand_logical_immediate()` plus global `LITable[1 << 13]` and `aarch64_init_LIT_table()` precompute logical-immediate masks; `dexLogicalImmediate()` depends on that table being initialized.
  - Addressing helpers/macros: `SCALE`, `OPT_SCALE`, `extend()`, plus enums/types used throughout (`WriteBack`, `Scaling`, `Extension`, `Shift`, `CondCode`, `FRegister`).
  - Major decoder families visible here:
    - scalar/memory: `dexPseudo`, `dexLoadLiteral`, `dexAddSubtractImmediate`, `dexAddSubtractShiftedRegister`, `dexAddSubtractExtendedRegister`, `dexAddSubtractWithCarry`, `CondCompare`, `dexPCRelAddressing`, `dexLogicalImmediate`, `dexMoveWideImmediate`
    - AdvSIMD: `dexAdvSIMD0`, `dexAdvSIMD1`, many `do_vec_*` / `do_scalar_*` helpers
    - scalar FP: `dexSimpleFPDataProc{1,2,3}Source`, `dexSimpleFPImmediate`, `dexSimpleFPCompare`, `dexSimpleFPIntegerConvert`, `dexSimpleFPCondCompare`, `dexSimpleFPCondSelect`

- **Dependencies:**
  - Internal simulator headers: `aarch64-sim.h`, `simulator.h`, `cpustate.h`, `memory.h`, `sim-signal.h`, and `defs.h` first.
  - Relies heavily on `aarch64_get_*` / `aarch64_set_*` accessors for registers, SIMD lanes, FP registers, memory, PC, CPSR, FPSR.
  - Uses math-library behavior (`fabs[f]`, `sqrt[f]`, `round[f]`, `trunc[f]`, `isnan`, `isinf`, `fpclassify`) for FP semantics, so simulator behavior is partly host-libm-coupled.

- **Integration role:**
  - This file is the semantic engine beneath the simulator’s fetch/decode loop. Each helper implements one encoding family, with comments documenting exact bit layouts, making it a bridge between ISA encoding and simulator state transitions.
  - Tracing hooks (`TRACE_DECODE`, `TRACE_EVENTS`, `TRACE_DISASM`, `TRACE_INSN`) suggest it also supports disassembly/debug workflows, not just execution.
  - Memory/register helpers enforce ABI-relevant AArch64 rules such as SP-vs-ZR handling, sign/zero extension, writeback hazards, and lane sizing.

- **Risks / visible gaps:**
  - Many explicit unimplemented paths: `HALT_NYI`, `TODO`, and whole stubs like `dexSimpleFPFixedConvert()`, prefetch ops, missing half-float/vector cases.
  - Exclusive access is simplified: `stxr()` always stores and returns success (`rs = 0`), so true reservation/monitor semantics are absent.
  - FP exception/NaN behavior is incomplete in multiple places (`FIXME` around compare/conversion/rounding semantics).
  - Some visible code looks bug-prone:
    - `do_vec_FminmaxNMP()` double path writes lane 0 twice.
    - `do_vec_TRN()` uses constant `1 * 2 + 1` / `1 * 2 + 1` style indexing where `i * 2 + 1` is expected.
    - `do_FRINT()` computes tie-to-even fixup into `rval` for doubles, then stores `round(dval)` instead.
  - The chunk ends mid-function (`bfm`), so bitfield handling and later decode coverage are incomplete in this view.

- **Study notes:**
  - The file is easiest to read as families of semantics rather than linearly: load/store, integer ALU, logical immediates, AdvSIMD/vector, scalar FP, integer/FP conversion.
  - Comments above nearly every helper encode the ISA layout; they are the fastest way to map instruction bits to behavior.
  - Repeated patterns matter: many helpers pre-read source lanes before writing destinations to avoid aliasing bugs; where that is missing, review carefully.
  - For follow-up research, track how top-level dispatch reaches these helpers and where `aarch64_init_LIT_table()` is called; both are essential to correctness but not shown in this chunk.
