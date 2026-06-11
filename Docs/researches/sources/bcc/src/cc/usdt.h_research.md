# Research: sources/bcc/src/cc/usdt.h

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/usdt.h`
- Purpose: declarations for USDT probe discovery, argument parsing, code generation, and context/probe management.
- Important symbols: `USDT_PROGRAM_HEADER`, `COMPILER_BARRIER`, `Argument`, per-arch `ArgumentParser*` classes, `Location`, `Probe`, `Context`.
- Dependencies/config: relies on proc/symbol helpers, `vendor/optional.hpp`, and architecture-specific register syntax. `Argument` models constants, dereferences, registers, and scaled indexed forms.
- Integration role: core C++ layer behind BCC USDT APIs, turning ELF note metadata into uprobe attachments and generated BPF-side argument readers.
- Risks: architecture-specific parsers are complex and partially ad hoc; generated code depends on exact register naming and `pt_regs` layout. Semaphore management mutates target process memory.
