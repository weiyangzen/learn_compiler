# Research: sources/binutils-gdb/bfd/lynx-core.c

Source group: `group-000141-bd653653d698`
Grouped report: `Docs/researches/groups/group-000141-bd653653d698_research.md`

## `sources/binutils-gdb/bfd/lynx-core.c`
- Purpose: LynxOS core-file reader backend guarded by `#ifdef LYNX_CORE`; it recognizes a Lynx core dump, stores minimal process metadata, and exposes stack/data/register pseudo-sections to BFD/GDB.
- Important symbols/configuration: `struct lynx_core_struct` in `bfd->tdata`; access macros `core_hdr`, `core_signal`, `core_command`; `make_bfd_asection` helper; `lynx_core_file_p` parses the file, reads `pssentry`, thread contexts, builds `.stack`, `.data`, `.reg`, and `.reg/<tid>` sections; `lynx_core_file_failing_command` / `lynx_core_file_failing_signal` expose metadata.
- Dependencies: Lynx host headers (`sys/conf.h`, `sys/proc.h`, etc.), Lynx types like `pssentry`, `core_st_t`, `PNMLEN`, `BUILDPID`; BFD allocation/IO helpers and section constructors. It aliases common core hooks with `generic_core_file_matches_executable_p` and `_bfd_nocore_core_file_pid`.
- Integration role: target-specific core parser that converts OS-specific dump layout into generic BFD sections so higher layers can inspect registers, stack, and data.
- Risks: layout assumptions are host/OS-specific, especially `getpagesize()` and the SPARC `.data` page-boundary adjustment; section file offsets are computed directly from dump layout with little validation; only the first thread’s `currsig` is used for failing signal; malformed headers can produce partial section state before cleanup.
- Study notes: read `lynx_core_file_p` linearly. The file format model is “header at offset 0, thread contexts at page 1, then stack, then data, plus pseudo-register sections mapped back into the thread-context block.”
