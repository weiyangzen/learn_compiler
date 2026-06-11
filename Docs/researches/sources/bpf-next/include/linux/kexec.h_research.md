# Research: sources/bpf-next/include/linux/kexec.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kexec.h`
- Purpose: main kexec/kdump interface spanning image segments, file-based loaders, purgatory, crash kernels, memory placement, and machine hooks.
- Important symbols/config:
  - segment/image ABI: `struct kexec_segment`, `struct kimage`, `kimage_entry_t`, `KEXEC_*` flags.
  - file mode support: `struct purgatory_info`, `struct kexec_file_ops`, `struct kexec_buf`, loader probe/load/cleanup hooks.
  - core APIs/hooks: `machine_kexec*()`, `kernel_kexec()`, `kexec_add_buffer()`, `kexec_locate_mem_hole()`, ELF helpers, crash helpers.
  - arch-required macros: `KEXEC_SOURCE_MEMORY_LIMIT`, `KEXEC_DESTINATION_MEMORY_LIMIT`, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`.
- Dependencies: VM/core dump/crash infrastructure, ELF, randomization for crash dump placement, architecture-specific kexec hooks, verification/signature support, reserved memory handling.
- Integration role: contract between generic kexec core, architecture code, image format loaders, and crash dump support.
- Risks:
  - several fields and hooks are only present under config subsets (`KEXEC_FILE`, `CRASH_DUMP`, `IMA_KEXEC`, `CRASH_HOTPLUG`);
  - structure comments emphasize UAPI layout identity for `struct kexec_segment`, so even small changes are ABI-sensitive.
  - wrong memory-limit/alignment handling is fatal to boot handoff correctness.
- Study notes: the header cleanly separates ordinary segment-based kexec, file-based loaders, ELF image parsing, and crash-kernel extras, but they all converge in `struct kimage`.
