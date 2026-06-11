# Research: sources/binutils-gdb/opcodes/sysdep.h

Source group: `group-000578-0b34af8fcf74`
Grouped report: `Docs/researches/groups/group-000578-0b34af8fcf74_research.md`

## `sources/binutils-gdb/opcodes/sysdep.h`
- Purpose: portability umbrella header for the opcodes library, intended to be included instead of `config.h`.
- Important symbols/configuration: compile-time guard `#ifdef PACKAGE` error; includes `config.h`, `<stdlib.h>`, `<string.h>`, and `ansidecl.h`; fallback declaration for `stpcpy`; `opcodes_error_handler` alias; `OPCODES_SIGJMP_BUF`, `OPCODES_SIGSETJMP`, `OPCODES_SIGLONGJMP` abstraction over `sigsetjmp` vs `setjmp`.
- Dependencies: generated `config.h` feature macros like `HAVE_DECL_STPCPY` and `HAVE_SIGSETJMP`; `_bfd_error_handler` must exist in the broader binutils/BFD environment.
- Integration role: centralizes host/compiler feature handling so opcode/disassembler sources can assume a consistent environment without including `config.h` directly.
- Risks: inclusion contract is strict; code that includes `config.h` separately may trip the guard or create inconsistent feature visibility. The jump-buffer abstraction intentionally changes signal-mask behavior depending on platform support.
- Study notes: this file is small but foundational. Many sources rely on it for `strcmp`, `abort`, and portability macros without mentioning those headers directly.
