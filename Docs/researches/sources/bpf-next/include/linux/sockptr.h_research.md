# Research: sources/bpf-next/include/linux/sockptr.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/sockptr.h`
Introduces `sockptr_t`, a tagged “universal pointer” that may reference user or kernel memory, allowing common socket-option and socket-API helpers to avoid open-coded address-space branching. The main API is copy helpers (`copy_from_sockptr*`, `copy_to_sockptr*`, `copy_struct_from_sockptr`, `copy_safe_from_sockptr`), duplication helpers (`memdup_sockptr*`), string copy, and zero-checking. Dependencies are `slab.h` and `uaccess.h`; user copies propagate `copy_from_user`/`copy_to_user` semantics while kernel copies fall back to `memcpy`. The main risk is unsafe size handling: the header marks raw `copy_from_sockptr()` deprecated because callers must validate user-provided lengths first, and `copy_struct_from_sockptr()` explicitly enforces “trailing bytes must be zero” for forward/backward compatible struct copying.
