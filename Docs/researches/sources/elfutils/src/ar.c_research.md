# Research: sources/elfutils/src/ar.c

Source group: `group-004718-965653efca9d`
Grouped report: `Docs/researches/groups/group-004718-965653efca9d_research.md`

## `sources/elfutils/src/ar.c`
Purpose: full `ar` implementation for creating, listing, extracting, deleting, moving, and replacing archive members, with symbol-table regeneration support.

Important symbols/configuration:
- Operation enum: `oper_delete`, `oper_move`, `oper_print`, `oper_qappend`, `oper_replace`, `oper_list`, `oper_extract`.
- Modifiers: `verbose`, `preserve_dates`, `instance_specifed`, `dont_replace_existing`, `allow_truncate_fname`, `force_symtab`, `suppress_create_msg`, `full_path`, `update_newer`, `ipos`.
- `parse_opt()`: enforces one command and records modifiers.
- `open_archive()`: opens file and optionally creates `Elf *` with `ELF_C_READ_MMAP` / `ELF_C_RDWR_MMAP`.
- `do_oper_extract()`, `do_oper_delete()`, `do_oper_insert()`: core operation handlers.
- `write_member()`: copies existing archive ranges while patching headers for long-name table references.
- `remember_long_name()`: delegates long-name handling to `arlib_add_long_name()`.
- `no0print()`: formats fixed-width archive header fields without trailing NUL.

Dependencies/integration:
- Uses `libelf` archive iteration APIs (`elf_begin`, `elf_next`, `elf_getarhdr`, `elf_rawfile`).
- Uses `arlib` for archive symbol table and long-name table generation.
- Shares `-D/-U` flags through `arlib_argp_children`.

Risks:
- Uses `alloca` for many transient `struct armem` nodes and arrays; very large archives or member lists could pressure stack.
- Filename truncation fallback under `ENAMETOOLONG` is lossy and can silently target truncated names if allowed.
- Archive rewrite paths are complex and manually preserve ownership/mode; failures mid-rewrite rely on temp-file cleanup correctness.
- `update_newer` compares archive member time against archive file `st.st_mtime`, not a per-member source timestamp baseline from the archive itself, which is subtle and worth verifying semantically.

Study notes:
- Core data model is “read old archive, build member list and symbol tables, rewrite whole archive”.
- `force_symtab` during extraction/listing is notable: even read-like operations can trigger archive rewrite if the index must be regenerated.
- Archive contents `/` and `//` are treated specially as symbol and long-name tables.
