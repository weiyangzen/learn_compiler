# Research: sources/binutils-gdb/gas/config/obj-coff-seh-shared.c

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-coff-seh-shared.c`
- Purpose: shared helpers for COFF SEH support, mainly managing derived `.pdata`/`.xdata` sections and common directive validation helpers.
- Important symbols/configuration: global state `seh_ctx_cur`, `seh_hash`, `x_segcur`, `p_segcur`; helpers `get_pxdata_name`, `make_pxdata_seg`, `seh_hash_find_or_make`, `seh_validate_seg`, `switch_xdata`, `switch_pdata`, `verify_context`, `skip_whitespace_and_comma`.
- Dependencies: depends on `obj-coff-seh.h`, GAS section APIs (`subseg_new`, `subseg_set`), BFD section naming/flags, and string-hash helpers.
- Integration role: abstracts section naming, section creation, and current-context validation away from architecture-specific SEH directive parsing.
- Risks/study notes: maintains mutable global state across directives; incorrect nesting or missing cleanup could poison later directives. Derived section naming intentionally preserves suffixes after `.` or `$`, which is important for PE/COFF subsection conventions and linkonce behavior.
