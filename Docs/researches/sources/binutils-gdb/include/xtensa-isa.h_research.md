# Research: sources/binutils-gdb/include/xtensa-isa.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/xtensa-isa.h`
- Purpose: public API for introspecting, decoding, encoding, and querying configurable Xtensa ISAs.
- Important symbols: opaque handle `xtensa_isa`, entity ID typedefs, error enum `xtensa_isa_status`, instruction-buffer helpers, lifecycle APIs (`xtensa_isa_init/free`), and a broad query surface for formats, opcodes, operands, regfiles, states, sysregs, interfaces, and functional units.
- Integration role: this is the stable front door for assemblers, disassemblers, simulators, and code generators needing target-specific ISA knowledge without hard-coded tables.
- Dependencies: only primitive C/C++ support; concrete behavior is backed by internal tables from `xtensa-isa-internal.h`.
- Risks/study notes: API is intentionally low-level and stateful. Many functions return `XTENSA_UNDEFINED` or status codes rather than hard failures, so callers must check aggressively to avoid silently treating invalid encodings as real instructions.
