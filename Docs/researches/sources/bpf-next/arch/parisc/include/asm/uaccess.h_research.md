# Research: sources/bpf-next/arch/parisc/include/asm/uaccess.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/uaccess.h`
Purpose: low-level user/kernel memory access primitives with PA-RISC fault-table handling.

Important symbols/configuration:
- Defines `get_user`/`put_user` aliases to arch macros.
- `__get_user_internal()` and `__put_user_internal()` dispatch on access size 1/2/4/8.
- Inline asm uses `ASM_EXCEPTIONTABLE_ENTRY_EFAULT` fixups.
- Separate 32-bit 64-bit-load/store helpers (`__get_user_asm64`, `__put_user_asm64`) on non-64-bit kernels.
- Declares higher-level helpers: `strncpy_from_user`, `lclear_user`, `strnlen_user`, `raw_copy_{to,from}_user`.

Dependencies/integration:
- Depends on page/cache/extable/pgtable definitions and segment register constants (`SR_USER`, `SR_KERNEL`).
- Central to copy_to/from_user, nofault probing, and fault recovery.

Risks/study notes:
- Extremely ABI- and instruction-sensitive; size switch default hits `BUILD_BUG()`.
- Comments note unusual GCC aliasing/clobber strategy for store macros.
- `__probe_user_internal()` adds a post-load probe step, so successful load does not guarantee safe user accessibility until that probe passes.
