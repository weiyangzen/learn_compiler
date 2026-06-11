# Research: sources/bpftool/include/linux/err.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/include/linux/err.h`
Minimal kernel-style error-pointer helpers for userspace code: `ERR_PTR`, `PTR_ERR`, `IS_ERR`, `IS_ERR_OR_NULL`, and `MAX_ERRNO`. It depends on Linux types plus `asm/errno.h`.

Integration role is preserving common kernel idioms in bpftool code. Risk/study note: pointer-as-error conventions assume the same signed/unsigned address-space expectations as kernel code.
