# Research: sources/bpf-next/arch/alpha/include/asm/uaccess.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/uaccess.h`
Purpose: user-memory access primitives, exception-table emission, copy/clear helpers. Key symbols: `get_user/put_user`, `EXC`, `__get_user_*`, `__put_user_*`, `raw_copy_{to,from}_user()`, `clear_user()`. Depends on `access_ok`, Alpha load/store assembly, and `asm/extable.h`. Role: foundational safe user-access layer used by syscalls, futexes, signal code, etc. Risks/study: recovery relies on hand-built `__ex_table` entries; loads/stores are direct because kernel/user share address space, so fault fixup is the safety mechanism.
