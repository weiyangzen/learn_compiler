# Research: sources/binutils-gdb/gdb/stubs/i386-stub.c

Source group: `group-000358-5d030df206c3`
Grouped report: `Docs/researches/groups/group-000358-5d030df206c3_research.md`

## `sources/binutils-gdb/gdb/stubs/i386-stub.c`
Purpose: 32-bit x86 remote GDB stub that installs exception handlers, snapshots CPU state into `registers[NUMREGS]`, speaks the classic remote serial protocol, and resumes execution via hand-written `iret` restoration.

Important symbols/configuration:
- `NUMREGS`, `NUMREGBYTES`, `enum regnames`: define the register file layout GDB sees.
- `SAVE_REGISTERS1/2`, `SAVE_ERRCODE`, `CHECK_FAULT`: inline asm macros that build trap handlers and special-case faulting memory accesses.
- `mem_fault_routine`, `mem_err`, `mem2hex`, `hex2mem`: controlled probing path for `m`/`M` packets.
- `set_debug_traps`, `breakpoint`, `_returnFromException`, `handle_exception`: main integration surface.

Dependencies:
- External target hooks: `putDebugChar`, `getDebugChar`, `exceptionHandler`.
- ABI dependence on exact 386 interrupt frame layout and segment-register conventions expected by GDB.

Integration role:
- Owns trap vectors 0/1/3/4/5/6/7/8/9/10/11/12/13/14/16.
- Switches to a private debugger stack (`remcomStack`) before packet processing.
- Bridges hardware faults and GDB remote packets (`g/G/P/m/M/c/s/k/?/d`).

Risks:
- File appears to contain a syntax error at `*ptr = '\0'` in `handle_exception` (missing semicolon in the visible text).
- Heavy inline asm and absolute symbol naming (`_registers`, `_mem_fault_routine`) make this compiler/assembler sensitive.
- `mem2hex`/`hex2mem` set `mem_fault_routine` but only clear it on the non-early-return path; fault exits leave cleanup implicit and worth verifying.
- `newPC` is assigned but unused.
- No bounds validation on register writes beyond packet parsing; protocol assumes trusted debugger.

Study notes:
- Compare this with other legacy `*-stub.c` files: same packet core, architecture-specific trap save/restore.
- Focus on how exception 13/11/14 route through `CHECK_FAULT` to turn page/protection faults during memory access into protocol `E03` instead of recursive debugger traps.
