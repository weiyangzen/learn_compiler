# Research: sources/bpftrace/src/bfd-disasm.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bfd-disasm.cpp`
- Purpose: libbfd-based instruction-boundary checker used for uprobe offset safety.
- Important symbols: `BfdDisasm` ctor/dtor, `fprintf_nop`, optional `fprintf_styled_nop`, `is_aligned_buf()`, `BfdDisasm::is_aligned()`.
- Dependencies: libbfd/disassembler APIs, `/proc/self/exe` lookup via `util::get_pid_exe("self")`, file I/O.
- Integration role: implementation of the `IDisasm` interface used by attachment safety checks.
- Risks:
  - Uses host-process architecture metadata (`/proc/self/exe`) to initialize disassembly, so cross-arch or unusual environments may fail.
  - Reads only a small window (`pc + 100`) from the target binary; enough for alignment checks, not full decoding.
