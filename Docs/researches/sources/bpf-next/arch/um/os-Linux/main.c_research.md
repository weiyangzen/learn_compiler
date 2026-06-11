# Research: sources/bpf-next/arch/um/os-Linux/main.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/main.c`
Purpose: host process entry point before handing off to UML kernel boot. Important symbols: `main()`, `set_stklim()`, `install_fatal_handler()`, `setup_env_path()`, `__wrap_malloc/calloc/free()`. Dependencies: `personality(ADDR_NO_RANDOMIZE)`, environment/path setup, `scan_elf_aux()`, `linux_main()`, shutdown helpers, and UML allocators. Integration role: establishes host process environment, re-execs without ASLR if needed, and interposes malloc/free so kernel allocations route into UML memory after boot. Risks/study notes: wrapped allocation/free rely on address-range classification (`uml_physmem`, `start_vm`, `end_vm`), so bad bounds would corrupt freeing behavior.
