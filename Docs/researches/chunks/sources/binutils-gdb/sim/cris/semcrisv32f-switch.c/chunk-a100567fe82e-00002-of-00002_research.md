## `sources/binutils-gdb/sim/cris/semcrisv32f-switch.c`

This chunk is the back half of a large semantic dispatch switch for the CRIS v32f simulator. Each `CASE (sem, INSN_...)` block implements one decoded instruction by reading operands from `ARGBUF`, mutating simulated CPU/register/memory state, updating condition flags, tracing results, and advancing or redirecting `vpc`. The file is clearly macro-generated or CGEN-driven rather than hand-written.

**Important symbols and patterns**
- `SEM_ARG`, `SEM_ARGBUF`, `SEM_NEXT_VPC`, `NEXT(vpc)`, `SEM_BRANCH_*`: simulator dispatch/flow-control scaffolding.
- `ARGBUF *abuf` with per-format `#define FLD(f) abuf->fields...`: decoded operand access depends on instruction format.
- `GET_H_GR` / `SET_H_GR`, `GET_H_SR` / `SET_H_SR`, `CPU(h_*bit)`, `SET_H_*`: register and flag accessors for simulator state.
- `GETMEMQI/HI/SI`, `SETMEMSI`: memory side effects for byte/word/dword forms.
- `CGEN_TRACE_RESULT(...)`: per-side-effect tracing hook; `written` bitmask records modified architectural outputs for some instructions.
- `GET_H_INSN_PREFIXED_P()` and `GET_H_PREFIXREG_V32()`: prefix-addressing state used by `addo*`/`addi-acr*` and many memory forms; most ordinary instructions explicitly clear this state afterward.

**Visible instruction families**
- Multiply: `INSN_MULS_{B,W,D}` and `INSN_MULU_{B,W,D}` compute 64-bit products in `DI`, store low 32 bits to a general register and high 32 bits to `SR[7]`, then update `cbit/nbit/zbit/vbit`.
- Arithmetic/logical scalar ops: `MCP`, `DSTEP`, `ABS`, `AND*`, `OR*`, `XOR`, `BOUND*`, `BTST*`, `LZ`.
- Shift/bit manipulation: `SWAP`, `ASRR_*`, `ASRQ`, `LSRR_*`, `LSRQ`, `LSLR_*`, `LSLQ`.
- Control flags and exception state: `SETF`, `CLEARF`, `RFE`, `SFE`, `RFN`, `RFG`, `HALT`, `BREAK`.
- Branch/jump/call forms: `BCC_*`, `BA_*`, `JAS_*`, `JASC_*`, `BAS_*`, `BASC_*`, `JUMP_P`, plus helper-driven flow ops like `FIDXI`, `FTAGI`, `FIDXD`, `FTAGD`.
- Prefix/address computation: `ADDOQ`, `ADDO_*`, `ADDO_C*`, `ADDI_ACR_*` populate `prefixreg` and set `insn-prefixed-p` instead of completing a normal data op.

**Dependencies and integration role**
- This code depends heavily on CGEN-style helper macros and simulator runtime helpers such as `crisv32f_branch_taken`, `cris_flush_simulator_decode_cache`, `crisv32f_halt_handler`, `crisv32f_break_handler`, `crisv32f_rfg_handler`, and the `fidx*/ftag*` handlers.
- It sits at the instruction-execution boundary: decoder output is already in `abuf`, and these cases translate that into concrete architectural state transitions for the CRIS simulator.

**Risks / things to watch**
- Extensive repetition across `.b/.w/.d` variants increases the chance of width-specific drift. The byte/word forms preserve untouched upper register bits via `GET_H_RAW_GR_ACR`; dword forms overwrite the full register.
- Prefix-state handling is subtle. Most cases clear `xbit` and `insn-prefixed-p`; `addo*`/`addi-acr*` deliberately leave prefix state armed for the next instruction.
- Memory forms choose destination register with expressions like `((ANDIF (GET_H_INSN_PREFIXED_P (), NOTSI (FLD (f_memmode)))) ? ...)`, which is compact but hard to audit.
- Branch condition decoding is open-coded repeatedly for `BCC_*` and `SCC`; any condition-code bug would need fixing in multiple places unless generation source is changed.
- `SWAP` is especially opaque: a 16-way `swapcode` dispatch with nested bit-permutation expressions and explicit runtime errors for invalid codes.
- `LZ` is implemented as 32 repeated conditional left shifts rather than a loop or intrinsic; correct but cumbersome to inspect.

**Study notes**
- Read these cases as templates: operand fetch, compute temp(s), write architectural result, update flags, clear prefix/xbit unless the instruction is itself prefix-producing, then `NEXT(vpc)` or branch.
- For CRIS flag behavior, this chunk shows `zbit` often depends on previous `xbit` (`((CPU (h_xbit)) ? (CPU (h_zbit)) : (1))` or similar), so “zero” semantics are not plain overwrite-on-zero.
- `written` matters mainly for memory/post-increment/branch bookkeeping; not every state write sets it.
- The helper-backed control-flow instructions are the key non-local effects in this chunk; exact trap/cache semantics are delegated out and not visible here.
