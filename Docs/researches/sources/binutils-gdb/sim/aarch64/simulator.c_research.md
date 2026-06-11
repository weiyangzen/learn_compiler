# Research: sources/binutils-gdb/sim/aarch64/simulator.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/sim/aarch64/simulator.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/sim/aarch64/simulator.c/chunk-ff1efff5335d-00001-of-00002_research.md` |
| 2 | 262144-366399 | `Docs/researches/chunks/sources/binutils-gdb/sim/aarch64/simulator.c/chunk-ff1efff5335d-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ff1efff5335d-00001-of-00002`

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

### Chunk 2: `chunk-ff1efff5335d-00002-of-00002`

## `sources/binutils-gdb/sim/aarch64/simulator.c`

This chunk is the core of the AArch64 simulator’s interpreter loop. It decodes instruction bitfields directly from the fetched 32-bit word and executes major instruction families: data-processing immediate/register forms, scalar and SIMD load/store variants, branch/control-flow, exception/system instructions, and the top-level fetch/decode/step/run lifecycle.

- **Purpose:** Implements decode-and-execute handlers for AArch64 instruction groups, then drives them from `aarch64_step()`, `aarch64_run()`, and `aarch64_init()`.
- **Key dispatch entry points:** `dexDPImm()`, `dexLdSt()`, `dexDPReg()`, `dexBr()`, and `aarch64_decode_and_execute()`. These are the visible “group routers” for immediate ops, load/store, register data processing, and branch/exception/system instructions.
- **Important instruction handlers in view:**
  - Bitfield/extract immediate: `dexBitfieldImmediate()`, `dexExtractImmediate()`, `do_EXTR_32()`, `do_EXTR_64()`.
  - Scalar load/store addressing modes: `dexLoadUnscaledImmediate()`, `dexLoadImmediatePrePost()`, `dexLoadRegisterOffset()`, `dexLoadUnsignedImmediate()`, plus many size-specific helpers such as `ldrsb32_*`, `fstr*_*`, pair-load/store helpers, and exclusive load/store dispatch.
  - Advanced SIMD/FP memory ops: `do_vec_load_store()` plus `vec_load()`, `vec_store()`, `LD1/2/3/4`, `ST1/2/3/4`, single-lane forms, and replicate forms (`do_vec_LDnR()`).
  - Register data processing: `dexLogicalShiftedRegister()`, `dexCondSelect()`, `dexDataProc1Source()`, `dexDataProc2Source()`, `dexDataProc3Source()`.
  - Bit/count/reverse helpers: `leading32()`, `leading64()`, `cls*`, `clz*`, `rbit*`, `rev*`, `revh*`.
  - Variable shift/divide/multiply family: `lslv*`, `lsrv*`, `asrv*`, `rorv*`, `udiv*`, `cpuiv*` (signed divide), `madd/msub`, `smaddl/smsubl`, `smulh`, `umaddl/umsubl`, `umulh`, `mul64hi()`.
  - Branch/system/exception: `buc()`, `bl()`, `br()`, `blr()`, `ret()`, `dexBranchImmediate()`, `dexCompareBranchImmediate()`, `dexTestBranchImmediate()`, `dexCondBranchImmediate()`, `dexBranchRegister()`, `dexExcpnGen()`, `dexSystem()`, `handle_halt()`, `do_mrs()`, `do_MSR_*()`, `do_SYS()`.
- **Configuration/ABI-relevant behavior:**
  - Instruction fields are extracted with `INSTR(...)`; invalid encodings trap via `HALT_UNALLOC`; unimplemented paths use `HALT_NYI`.
  - Architectural SP-vs-ZR semantics are carried through register access helpers via `SP_OK` and `NO_SP`.
  - Fetch is always little-endian in `aarch64_step()`, using `sim_core_read_buffer()` and `endian_le2h_4()`.
  - `handle_halt()` implements a small Angel semihosting surface, including heap info, fake file open/close, clock, command line, tty query, write, and report-exception.
  - Branch tracing uses `TRACE_BRANCH_*` and a file-static `stack_depth` counter for call/return indentation.
- **Dependencies visible in this chunk:** simulator state/memory/register helpers such as `aarch64_get_reg_*`, `aarch64_set_reg_*`, `aarch64_get_mem_*`, `aarch64_set_mem_*`, vector/FP accessors, `dispatchGroup()` and other secondary dispatch helpers, condition-code evaluation, PC helpers, event engine hooks, and trace/logging macros.
- **Integration role:** This file is the execution engine for the AArch64 sim. `aarch64_step()` fetches one instruction, `aarch64_decode_and_execute()` selects the handler, and `aarch64_run()` loops until top-level return or a halt/exception path stops the engine.
- **Risks and correctness notes:**
  - Many encodings deliberately stop at `HALT_NYI`, especially some FP byte/halfword memory forms, ERET/DRPS, several system ops, and parts of exclusive load/store coverage.
  - `fstrb_scale_ext()` appears suspicious: when `scaling != Scaled` it sets displacement to `0` instead of the extended register offset; for byte accesses, scaled/unscaled should still preserve the offset magnitude.
  - `ldrsb32_wb()` writes back with `NO_SP` even though the comment says `rn` may be `SP`; nearby writeback helpers often use `SP_OK`, so this is worth verifying.
  - The visible `signOfU64` macro looks malformed (`value_u64` vs `_value_u64`, and unbalanced parentheses). If this is not a prompt transcription artifact, it is a build/correctness issue.
  - `smulh()` uses hand-rolled sign correction on top of `mul64hi()`; this is subtle and should be covered by dedicated edge-case tests.
  - Semihosting is intentionally narrow and host-coupled: `Open` fabricates descriptors, `Write` only expects stdout/stderr, and oversized writes are treated as fatal.
- **Study notes:** The comments above each function are effectively the local decode spec. The fastest way to understand or extend this interpreter is to start from `aarch64_decode_and_execute()`, then follow the secondary dispatchers (`dexLdSt`, `dexDPReg`, `dexBr`) and use the `INSTR(...)` field comments as the authoritative map for each encoding family.
