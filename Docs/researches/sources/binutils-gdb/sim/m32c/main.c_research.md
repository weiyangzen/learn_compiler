# Research: sources/binutils-gdb/sim/m32c/main.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/main.c`
Standalone CLI entry point for the M32C minisim. It parses options for tracing, verbose mode, raw/tcp console, disassembly, and default machine; loads a BFD object with `m32c_load`; then repeatedly disassembles, executes one `decode_opcode()` step, counts cycles, traces register changes, and optionally advances Timer A. Dependencies include most of the minisim subsystems plus optional networking/termios. Risks: this path is separate from libsim/GDB integration, so behavior differences can arise, especially around console handling and process exit.
