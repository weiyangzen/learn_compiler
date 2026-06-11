# Research: sources/bpf-next/arch/sh/kernel/sys_sh.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/sys_sh.c`
- Purpose: SH-specific syscall wrappers for nonstandard ABIs: legacy `old_mmap`, `sys_mmap2`, and user-exposed `sys_cacheflush`.
- Integration: `sys_cacheflush` validates the user range against a VMA, then performs D-cache/I-cache operations via SH cache helpers. Risk/study: `mmap2` uses a fixed 4K-shift ABI independent of `PAGE_SIZE`, which is a user ABI contract.
