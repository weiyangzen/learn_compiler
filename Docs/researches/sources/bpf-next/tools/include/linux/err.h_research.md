# Research: sources/bpf-next/tools/include/linux/err.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/err.h`
Purpose: kernel-style error-pointer encoding helpers for tools. Important symbols: `MAX_ERRNO`, `IS_ERR_VALUE`, `ERR_PTR`, `PTR_ERR`, `IS_ERR`, `IS_ERR_OR_NULL`, `PTR_ERR_OR_ZERO`, `ERR_CAST`. Dependencies/integration: uses `linux/compiler.h`, `linux/types.h`, and `asm/errno.h`; shared code can return pointer-or-error without source changes. Risk/study note: the scheme relies on architecture address-space holes as described in the comment; portability assumptions are important.
