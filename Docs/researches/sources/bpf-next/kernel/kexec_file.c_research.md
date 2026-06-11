# Research: sources/bpf-next/kernel/kexec_file.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/kexec_file.c`
Purpose: implements `kexec_file_load`, including kernel/initrd/cmdline ingestion, loader dispatch, signature/IMA handling, segment placement, purgatory digest setup, and image exchange into the global active slot.

Important symbols/configuration:
- Loader dispatch: `kexec_image_probe_default()`, `kexec_image_load_default()`, `kexec_image_post_load_cleanup_default()`.
- Temp-buffer cleanup: `kimage_file_post_load_cleanup()`.
- Signature path under `CONFIG_KEXEC_SIG`: `kexec_kernel_verify_pe_sig()`, `kimage_validate_signature()`, `sig_enforce`.
- Main setup/syscall: `kimage_file_prepare_segments()`, `kimage_file_alloc_init()`, `SYSCALL_DEFINE5(kexec_file_load, ...)`.
- Memory placement: `kexec_locate_mem_hole()`, `kexec_add_buffer()`, CMA fast path `kexec_alloc_contig()`.
- Purgatory integrity: `kexec_calculate_store_digests()`.
- Purgatory ELF relocation helpers under `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY`.

Dependencies:
- Reads files through `kernel_read_file_from_fd()`.
- Calls arch hooks for probing, relocation, excluded ranges, mem-hole selection, prepare/protect/unprotect.
- Integrates with IMA, KHO handover helpers, DMA CMA, ELF relocation logic, and purgatory symbols.

Integration role:
- High-level file-based entry path on top of `kexec_core.c`.
- Bridges architecture-specific image loaders with generic segment placement and final execution metadata.

Risks:
- Strong configuration branching: signature, IMA, purgatory, crash hotplug, handover, CMA.
- `kexec_add_buffer()` forbids adding segments after control pages exist; ordering bugs here are fatal.
- CMA allocation is opportunistic and must not overlap statically assigned regions; fallback logic matters.
- Purgatory relocation/symbol patching assumes valid embedded ELF metadata and architecture relocation support.

Study notes:
- Follow the syscall flow in order: permission/flags -> allocate/init -> `machine_kexec_prepare()` -> vmcoreinfo -> purgatory digests -> segment load -> `kexec_post_load()` -> global image swap.
- The purgatory code is a miniature ELF loader/relocator for a special in-kernel object, not a general module loader.
