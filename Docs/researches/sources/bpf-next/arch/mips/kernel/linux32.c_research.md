# Research: sources/bpf-next/arch/mips/kernel/linux32.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/linux32.c`
Purpose: compat syscall shims for 32-bit user space on 64-bit-capable MIPS kernels, primarily for 64-bit offsets and personality translation.

Key symbols/configuration: `merge_64()` is endian-dependent. Syscalls include `32_truncate64`, `32_ftruncate64`, `32_llseek`, `32_pread`, `32_pwrite`, `32_personality`, and non-`SYSCALL_DEFINE` helpers like `sys32_readahead`, `sys32_sync_file_range`, `sys32_fadvise64_64`, `sys32_fallocate`.

Dependencies/integration: delegates almost entirely to generic `ksys_*` or `sys_*` helpers, with ABI-specific reconstruction of split 64-bit arguments from 32-bit register halves.

Risks/study notes: correctness is endianness-sensitive because the high/low halves swap between `__MIPSEB__` and `__MIPSEL__`. `32_personality` preserves Linux32 behavior when userland requests plain `PER_LINUX`.
