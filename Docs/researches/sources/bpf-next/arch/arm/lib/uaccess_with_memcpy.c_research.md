# Research: sources/bpf-next/arch/arm/lib/uaccess_with_memcpy.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/uaccess_with_memcpy.c`
Alternative large-copy user write/clear implementation that pins writable destination pages and then uses `__memcpy`/`__memset` under `uaccess_save_and_enable()`. Core pieces are `pin_page_for_write()`, `__copy_to_user_memcpy()`, `arm_copy_to_user()`, `__clear_user_memset()`, and `arm_clear_user()`; behavior switches at a hardcoded `64` byte threshold when `CONFIG_UACCESS_WITH_MEMCPY` selects this object. Integration role is a faster path for larger writes; risks are MM/page-table locking complexity, hugepage/THP special cases, and the fact that faults are actively provoked with `__put_user(0, ...)` to establish writable mappings.
