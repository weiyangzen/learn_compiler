# Research: sources/bpf-next/include/uapi/linux/kexec.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kexec.h`
Purpose: kexec/kdump userspace ABI definitions. Important symbols: load flags `KEXEC_*`, file-load flags `KEXEC_FILE_*`, architecture encodings `KEXEC_ARCH_*`, `KEXEC_SEGMENT_MAX`, and non-kernel `struct kexec_segment`. Dependencies/integration: uses `__kernel_size_t` and fixed-width types; shared by kexec-tools and syscall wrappers for both classic `kexec_load` and file-based loading. Risks/study notes: architecture bits intentionally match ELF machine IDs, and `kexec_segment` is excluded for kernel builds, so dual-use code must respect the guard.
