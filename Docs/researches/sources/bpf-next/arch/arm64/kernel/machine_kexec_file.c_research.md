# Research: sources/bpf-next/arch/arm64/kernel/machine_kexec_file.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/machine_kexec_file.c`
Purpose: auxiliary `kexec_file` segment loader for initrd, DTB, and crash ELF headers. Important symbols are `kexec_file_loaders[]`, `arch_kimage_file_post_load_cleanup()`, `prepare_elf_headers()`, and `load_other_segments()`. Dependencies include OF/FDT helpers, crash dump memory-range enumeration, dm-crypt key loading, and generic `kexec_add_buffer()`. Integration role: complements `kexec_image.c` by arranging non-kernel payloads and crash metadata. Risks are placement constraints (initrd window, DTB 2MB-boundary rule), rollback on partial failure, and crash-header generation depending on current memory map exclusions. Study notes: `orig_segments` rollback is the key failure containment mechanism.
