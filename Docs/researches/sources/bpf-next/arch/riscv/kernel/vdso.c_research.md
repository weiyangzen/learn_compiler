# Research: sources/bpf-next/arch/riscv/kernel/vdso.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso.c`
Maps the RISC-V VDSO into user processes and selects between normal and CFI-built images. It builds a page list over the embedded VDSO ELF image, installs the VVAR mapping, then installs the executable special mapping and stores its base in `mm->context.vdso`.

Core pieces are `struct __vdso_info`, `__vdso_init()`, `vdso_init()`, and `__setup_additional_pages()`. Under `CONFIG_RISCV_USER_CFI`, `vdso_init()` switches to `vdso_cfi_start/end` when `RISCV_ISA_EXT_ZIMOP` is available. Compat builds get a separate `compat_vdso_info`.

Integration role is userspace ABI delivery for fast syscalls/helpers. Risk is mapping/layout correctness: VVAR size must match `VDSO_NR_PAGES`, and the CFI image selection depends on runtime ISA availability.
