# Research: sources/bpf-next/tools/include/nolibc/arch-arm64.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-arm64.h`
Purpose: ARM64 syscall ABI glue and startup entrypoint.

Important symbols/configuration: `__nolibc_syscall0..6` using `x8` for syscall number and `x0..x5` for args; `_start()` passes `sp` to `_start_c`.

Dependencies/integration: selected through `arch.h`, feeds all higher-level nolibc syscall wrappers.

Risks/study notes: comparatively simple because Linux AArch64 syscall ABI is uniform; no explicit errno fixup at this layer.
