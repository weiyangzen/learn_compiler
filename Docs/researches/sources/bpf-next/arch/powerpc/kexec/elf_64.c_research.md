# Research: sources/bpf-next/arch/powerpc/kexec/elf_64.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kexec/elf_64.c`
- Purpose: PPC64 `kexec_file_load` ELF loader for kernel images.
- Important symbols/config:
  - `elf64_load()` builds ELF metadata with `kexec_build_elf_info()`, loads the kernel via `kexec_elf_load()`, loads purgatory, optional crashdump segments, initrd, and generated FDT, then patches purgatory.
  - Uses two `kexec_buf` policies: bottom-up `kbuf` and top-down `pbuf`, constrained to `ppc64_rma_size`; crash kernels instead use `crashk_res`.
  - Crash path adds `load_crashdump_segments_ppc64()`, `crash_load_dm_crypt_keys()`, `setup_kdump_cmdline()`.
  - FDT sizing comes from `kexec_extra_fdt_size_ppc64()`, content updates from `setup_new_fdt_ppc64()`.
  - Loader registration is `kexec_elf64_ops`.
- Dependencies/integration:
  - Depends heavily on common kexec ELF helpers plus PPC64-specific helpers from `file_load.c`, `file_load_64.c`, and `ranges.c`.
  - Stores `image->arch.fdt` for later cleanup in post-load cleanup.
- Risks:
  - Many allocations and staged segments; partial failure paths matter.
  - FDT is only packed for non-crash or non-hotplug configurations, so later code must handle unpacked blobs for crash hotplug.
- Study notes:
  - This file is the top-level PPC64 file-loader pipeline; cross-reference each helper to understand how the final image is assembled.
