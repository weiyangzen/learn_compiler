# Research: sources/bpf-next/kernel/kexec_internal.h

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/kexec_internal.h`
Purpose: private glue header for kexec core/file code.

Important symbols/configuration:
- Declares internal helpers such as `do_kimage_alloc_init()`, `sanity_check_segment_list()`, `kimage_load_segment()`, `kimage_free()`.
- Defines the NMI-safe global lock API: `kexec_trylock()` / `kexec_unlock()` over `atomic_t __kexec_lock`.
- Under `CONFIG_KEXEC_FILE`, exposes `kimage_file_post_load_cleanup()`, `kexec_purgatory`, and `kexec_purgatory_size`.
- Under `CONFIG_KEXEC_HANDOVER`, declares `kho_locate_mem_hole()` and `kho_fill_kimage()`, otherwise supplies trivial inline stubs.

Dependencies:
- Includes only `<linux/kexec.h>` directly; expects broader type context from users.

Integration role:
- Centralizes private interfaces and config-dependent stubs so callers can compile without repeated `#ifdef`s.

Risks:
- Locking semantics matter: this is the serialization primitive for both normal and crash-image access, including NMI crash paths.
- Stubbed handover behavior defaults to success/no-op, so study callers with configs in mind.

Study notes:
- This file is useful as the minimal map of internal cross-file dependencies in the kexec subsystem.
