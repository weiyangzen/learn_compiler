# Research: sources/bpf-next/include/asm-generic/uaccess.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/asm-generic/uaccess.h`
Purpose: generic kernel/user copy and scalar access helpers for architectures sharing address space with userspace, especially NOMMU-style setups. Key symbols/config: `CONFIG_UACCESS_MEMCPY` switches scalar fast paths to inline unaligned loads/stores via `__get_user_fn()` / `__put_user_fn()`, while `get_user`, `put_user`, `clear_user`, `raw_copy_{from,to}_user`, and nofault macros define the public contract; `access_ok()`, `might_fault()`, and `__chk_user_ptr()` gate usage. Dependencies/integration: relies on `linux/string.h`, `asm-generic/access_ok.h`, unaligned helpers, and external `__get_user_bad()`, `__put_user_bad()`, `strncpy_from_user()`, `strnlen_user()`. Risks/study notes: these implementations assume plain memory access is valid once `access_ok()` passes, so they are much less fault-tolerant than arch-specific MMU-aware versions; scalar helpers hard-require compile-time sizes 1/2/4/8 and use force-casts heavily.
