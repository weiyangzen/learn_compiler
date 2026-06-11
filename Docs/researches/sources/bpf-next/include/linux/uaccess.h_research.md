# Research: sources/bpf-next/include/linux/uaccess.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/uaccess.h`
- Purpose: core kernel/user memory access API, from raw copy wrappers to scoped user-access regions and struct-versioning helpers.
- Important symbols/configuration: `copy_from_user()`/`copy_to_user()` and inatomic/raw variants; pagefault disable/enable; nofault copy helpers; `copy_struct_from_user()` / `copy_struct_to_user()` for extensible syscall structs; unsafe/scoped access macros; inline `get_user_inline()` / `put_user_inline()`. Behavior depends heavily on arch hooks from `asm/uaccess.h`.
- Dependencies: cleanup guards, fault injection, instrumentation, speculation barriers, scheduler state, copy-size hardening, and arch-provided user-access primitives.
- Integration role: one of the kernel’s key safety boundaries, centralizing object-size checks, fault handling, zero-padding rules, and fast-path user memory access patterns.
- Risks: semantics differ across helpers: only `copy_from_user()` zero-fills on short copy; inatomic variants require prevalidated access and non-sleeping context; scoped access macros rely on careful label placement and arch ASM-goto wrappers; architecture hooks can radically alter behavior.
- Study notes: `copy_struct_from_user()`/`to_user()` are important modern ABI helpers; `check_copy_size()` and `check_object_size()` integrate hardened usercopy protections.
