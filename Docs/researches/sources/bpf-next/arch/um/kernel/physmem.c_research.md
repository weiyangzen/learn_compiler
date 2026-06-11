# Research: sources/bpf-next/arch/um/kernel/physmem.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/physmem.c`
- Purpose: creates and maps UML “physical” memory using a temporary backing file, then exposes physical-to-file mapping for later use.
- Important symbols: `setup_physmem()`, `map_memory()`, `phys_mapping()`, `uml_mem_setup()`, globals `physmem_fd` and `high_physmem`.
- Dependencies/integration: relies on host file-backed mappings from `create_mem_file()`/`os_map_memory()`, linker symbol `__syscall_stub_start`, and memblock setup.
- Risks/study notes: only memory after the executable image is backed by the temp file mapping; the syscall stub page is explicitly copied into the file so user processes see it; `mem=` directly sets `physmem_size`.
