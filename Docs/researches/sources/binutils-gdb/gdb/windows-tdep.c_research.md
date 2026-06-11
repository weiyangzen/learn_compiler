# Research: sources/binutils-gdb/gdb/windows-tdep.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/windows-tdep.c`
- Purpose: Windows/Cygwin target glue for GDB ABI setup, synthetic Windows types, TIB/TEB inspection, shared-library XML reporting, signal-number mapping, PE import scanning for `cygwin1.dll`, Windows core module parsing, and a Cygwin signal-wrapper unwinder.
- Important symbols: `windows_get_tlb_type` builds/caches synthetic `tib`, `peb`, `peb_ldr_data`, `unicode_string`, and process-parameter types per `gdbarch`; `windows_get_siginfo_type` synthesizes `EXCEPTION_RECORD` with human-readable enums; `tlb_make_value` exposes lazy convenience var `$_tlb`; `display_one_tib`/`display_tib` back `info w32 tib`; `windows_xfer_shared_library` emits `<library>` XML using PE `.text` offset; `is_linked_with_cygwin_dll` parses `.idata` import descriptors directly.
- Dependencies/integration: heavily tied to `gdbarch`, target memory access (`target_get_tib_address`, `target_read`), PE/BFD helpers, solib machinery, internal convenience variables, and frame unwinding. `windows_init_abi[_common]` installs wide-char settings, DOS-path semantics, solib ops, siginfo typing, and signal-number translators.
- Risks: much logic depends on hard-coded Windows structure layouts/offsets and pointer width assumptions; PE import parsing trusts raw on-disk layout enough to warn-and-bail on inconsistencies; `cygwin_sigwrapper_frame_analyze` uses byte-pattern matching, so compiler/codegen drift can break unwinding.
- Study notes: this file is the main Windows target-dependence hub; the most reusable ideas are per-arch synthetic type caching, XML library list generation, and the separation between Windows vs. Cygwin signal semantics.
