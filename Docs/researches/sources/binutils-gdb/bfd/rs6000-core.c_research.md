# Research: sources/binutils-gdb/bfd/rs6000-core.c

Source group: `group-000147-3ccb8b80ad8b`
Grouped report: `Docs/researches/groups/group-000147-3ccb8b80ad8b_research.md`

## `sources/binutils-gdb/bfd/rs6000-core.c`
- Purpose: AIX RS/6000 XCOFF core-file reader. It detects AIX core dumps, normalizes multiple historical core header formats, exposes stack/register/loader/data regions as BFD sections, and provides executable-match / failing-command / failing-signal queries.
- Important symbols: `read_hdr`, `make_bfd_asection`, `rs6000coff_core_p`, `rs6000coff_core_file_matches_executable_p`, `rs6000coff_core_file_failing_command`, `rs6000coff_core_file_failing_signal`.
- Important configuration: almost all functionality is gated by `#ifdef AIX_CORE`. Format handling depends on AIX-version macros such as `AIX_CORE_DUMPX_CORE`, `CORE_VERSION_1`, `AIX_5_CORE`, `BFD64`; unions `CoreHdr`, `LdInfo`, and `VmInfo` abstract old/new and 32/64-bit layouts. Many `CNEW_*` / `COLD_*` macros normalize field access.
- Dependencies: heavy use of AIX system headers like `<sys/user.h>`, `<sys/ldr.h>`, `<sys/core.h>`, `<sys/systemcfg.h>` in addition to BFD core APIs. The file intentionally lives apart from `coff-rs6000.c` because of header conflicts.
- Integration role: this is a format probe/backend reader, not a relocator. On successful probe it stores a copied core header in `abfd->tdata`, sets architecture, and synthesizes sections such as `.stack`, `.reg`, `.ldinfo`, `.data`, `.vmdata`, `.aix-vmx`, `.aix-vsx` so debuggers/linker consumers can inspect the dump through normal BFD section APIs.
- Notable behavior: `rs6000coff_core_p` rejects unsupported 64-bit AIX 5 `core_dumpxx`, validates mandatory core flags, tolerates missing data segments but rejects missing stacks, warns on truncated cores, and walks loader info / VM region tables to expose additional dumped mappings. `rs6000coff_core_file_matches_executable_p` compares executable basenames from loader metadata rather than full paths.
- Risks/quirks: format detection is heuristic because there is “no magic number”; old-format stack-end handling uses hard-coded magic addresses; many checks are defensive against truncated/fuzzed files; 64-bit support is conditional and some old-format support disappears under `BFD64`; basename-only executable matching can false-positive if different binaries share a filename.
- Study notes: this file is mostly compatibility glue around unstable OS structs. The macro layer is the key to understanding it: first identify whether the core is “new” or “old”, then whether the process was 32/64-bit, then follow how offsets become synthetic BFD sections.
