# Research: sources/binutils-gdb/gdb/amd64-dicos-tdep.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/amd64-dicos-tdep.c`
- Purpose: OSABI support for DICOS on x86-64, with an ELF sniffer to recognize DICOS load modules.
- Important symbols: `amd64_dicos_init_abi` initializes generic AMD64 ABI then applies `dicos_init_abi`; `amd64_dicos_osabi_sniffer` checks target name `elf64-x86-64` and `dicos_load_module_p(abfd, 72)`.
- Dependencies: `amd64_init_abi`, SSE-only target description, DICOS helper APIs from `dicos-tdep.h`.
- Integration role: registers both an OSABI sniffer and the DICOS ABI initializer for AMD64 binaries.
- Risks: the sniffer hardcodes a 72-byte load-module header expectation; format variation would cause missed detection.
- Study notes: very small file; actual DICOS semantics live in shared DICOS support.
