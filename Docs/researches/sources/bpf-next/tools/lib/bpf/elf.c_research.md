# Research: sources/bpf-next/tools/lib/bpf/elf.c

Source group: `group-004426-c2070cc53dfd`
Grouped report: `Docs/researches/groups/group-004426-c2070cc53dfd_research.md`

## `sources/bpf-next/tools/lib/bpf/elf.c`
- Purpose: thin ELF/libelf helper layer for opening ELF files and resolving function/symbol file offsets for uprobe-style consumers.
- Important symbols: `elf_open()` / `elf_close()` manage `struct elf_fd`; `struct elf_sym_iter` plus `elf_sym_iter_new()` / `elf_sym_iter_next()` abstract symbol-table traversal; `elf_find_func_offset()` and `elf_find_func_offset_from_file()` resolve one function; `elf_resolve_syms_offsets()` and `elf_resolve_pattern_offsets()` resolve batches/patterns.
- Dependencies/configuration: depends on `libelf`/`gelf`, ELF section kinds (`SHT_DYNSYM`, `SHT_SYMTAB`, GNU version sections), and libbpf helpers like `glob_match` and `libbpf_ensure_mem`. GNU symbol version handling is explicit through `SHT_GNU_versym`/`SHT_GNU_verdef`.
- Integration role: translates symbol identities into file offsets, which is what the kernel expects for uprobes/uretprobes. It also resolves arbitrary symbol offsets for other libbpf attachment or instrumentation paths.
- Risks: ambiguity handling is subtle; multiple matches are tolerated only when offsets are identical or weak-binding rules break the tie. Stripped/static/shared-library differences change which symbol table is authoritative. Versioned symbol handling differs between dynsym and regular symtab, and offset `0` is treated as a failure case for attachment.
- Study notes: `elf_sym_offset()` is the essential transform: symbol virtual address minus section virtual base plus section file offset. Also note the deliberate search order differences: `elf_find_func_offset()` prefers `DYNSYM` first, while pattern resolution prefers `SYMTAB` first to avoid duplicate shared-library hits.
