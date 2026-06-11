# Research: sources/elfutils/src/elfclassify.c

Source group: `group-004718-965653efca9d`
Grouped report: `Docs/researches/groups/group-004718-965653efca9d_research.md`

## `sources/elfutils/src/elfclassify.c`
Purpose: standalone classifier for ELF-related files, archives, compressed/embedded ELF payloads, and semantic categories such as executable/shared/debug-only/kernel-module.

Important symbols/configuration:
- File/open state: `current_path`, `file_fd`, `elf`, `issue_found`.
- Verbosity and mode flags: `verbose`, `flag_only_regular_files`, `flag_any_ar_member`, `flag_compressed`, `flag_stdin`, `flag_print`, `flag_print_matching`.
- Classification state captured by booleans such as `has_program_load`, `has_dynamic`, `has_soname`, `has_pie_flag`, `has_dt_debug`, `has_symtab`, `has_debug_sections`, `has_modinfo`, `has_gnu_linkonce_this_module`.
- `run_classify()`: populates the above by parsing ELF header, program headers, sections, and dynamic tags.
- Predicate family: `is_loadable`, `is_shared`, `is_executable`, `is_program`, `is_library`, `is_debug_only`, `is_linux_kernel_module`, etc.
- `requirements[]`: per-classification positive/negative constraints selected by CLI.
- `check_ar_members()`: when `--any-ar-member` is set, requires at least one archive member to satisfy checks.

Dependencies/integration:
- Uses `libelf`, `gelf`, and `dwelf_elf_begin()` for compressed/embedded ELF handling.
- Operates as a filter tool: can read file lists from argv or stdin and optionally print matching/non-matching paths.

Risks:
- Classification heuristics intentionally encode policy, not just format facts; ambiguous ET_DYN cases can classify as both program and library depending on evidence.
- `check_ar_members()` has a suspicious `realloc(current_path, path_size)` where `current_path` points to `ar_path`, not the allocated `full_path`; that looks like a real bug in reallocation target management.
- Global mutable state makes reasoning about nested flows important, especially archive-member iteration.

Study notes:
- Best place in this subset to study elfutils’ semantic interpretation of ELF, especially PIE vs DSO ambiguity.
- Exit-status contract is explicitly encoded: `0/1/2` distinguish match failure from environmental errors.
