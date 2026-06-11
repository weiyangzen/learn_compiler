# Research: sources/bpf-next/arch/parisc/kernel/kexec_file.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/kexec_file.c`
- Purpose: `kexec_file_load` loader for ELF kernels on PA-RISC.
- Important symbols/config: `elf_load()` calls `kexec_build_elf_info()` and `kexec_elf_load()`, sets `image->start` from ELF entry, converts segment destinations to physical addresses with `__pa()`, and optionally adds initrd and cmdline buffers via `kexec_add_buffer()`. Exported loader table is `kexec_file_loaders[]` with only `kexec_elf_ops`.
- Dependencies: generic ELF/kexec helpers, OF/FDT headers (included but not used in visible code), `PAGE0->mem_free` for cmdline placement lower bound.
- Integration role: prepares an in-memory physical-image layout that `machine_kexec()` can later execute.
- Risks/study notes: function always returns `NULL` and reports errors only via side effects/loader conventions; cmdline placement is constrained between `PAGE0->mem_free + PAGE_SIZE` and `kernel_load_addr`, so low-memory layout assumptions are embedded here; all segment `mem` fields are rewritten to physical addresses after ELF loading.
