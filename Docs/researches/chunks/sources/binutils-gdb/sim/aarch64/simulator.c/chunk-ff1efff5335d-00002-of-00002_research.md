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
