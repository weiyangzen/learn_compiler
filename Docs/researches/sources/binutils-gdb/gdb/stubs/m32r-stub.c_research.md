# Research: sources/binutils-gdb/gdb/stubs/m32r-stub.c

Source group: `group-000358-5d030df206c3`
Grouped report: `Docs/researches/groups/group-000358-5d030df206c3_research.md`

## `sources/binutils-gdb/gdb/stubs/m32r-stub.c`
Purpose: M32R GDB stub with richer legacy remote support, including binary memory writes, CRC queries, trap-driven single-step emulation, and minimal syscall interception for semihosting-like stdout writes.

Important symbols/configuration:
- `NUMREGS 24`, `enum regnames`: M32R register map.
- `enum SYS_calls`: syscall numbers interpreted when exception vector `0` is used for simulated system calls.
- `stepping` context plus `prepare_to_step`, `finish_from_step`: software single-step support by patching instructions.
- `isShortBranch`, `isLongBranch`, `willBranch`, `branchDestination`, `branchSideEffects`: branch decoder/executor helpers.
- `stash_registers`, `cleanup_stash`, `restore_and_return`: assembly save/restore path.
- `qCRC` support via `crc32()` and binary `X` packet support via `bin2mem()`.

Dependencies:
- External hooks: `putDebugChar`, `getDebugChar`, `exceptionHandler`, and implicitly `getExceptionHandler`.
- Requires writable code memory for stepping/trap insertion.
- Depends on M32R instruction encoding details embedded in branch tables.

Integration role:
- Installs most vectors 0-16, uses a private debugger stack, and maps traps to remote protocol.
- Provides console-output packets (`O...`) through `gdb_putchar`/`gdb_write`.
- Handles a subset of target syscalls, especially `SYS_write` to stdout/stderr.

Risks:
- `mem_safe` lacks a final `return` for addresses beyond `BAD_RANGE_TWO_END`; visible code yields undefined behavior.
- Single-step emulation mutates target instructions in place; unsafe on ROM/flash and risky under concurrency/interrupts.
- `D` detach path is effectively stubbed out to `"OK"` without restoring saved vectors.
- Assembly/C synchronization around PSW/SPI/SPU/R15 is subtle; register writes must preserve stack mode invariants.

Study notes:
- This is the most instruction-semantic-heavy stub in the set; the branch analysis logic is the key architecture-specific part.
- Compare `prepare_to_step` against SH’s `doSStep`: both emulate step by patching future control-flow, but M32R also handles halfword slot alignment.
