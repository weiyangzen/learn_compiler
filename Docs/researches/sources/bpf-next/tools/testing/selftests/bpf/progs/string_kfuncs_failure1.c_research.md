# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/string_kfuncs_failure1.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/string_kfuncs_failure1.c`
Negative runtime selftest for string kfunc fault handling. It defines sentinel pointers (`user_ptr`, `invalid_kern_ptr`), arch-specific `USER_PTR_ERR`, and many `SEC("syscall")` probes with `__retval(...)` annotations from `bpf_misc.h` to assert errno behavior for NULL, userspace, and invalid kernel pointers; the main risk/study point is intentionally platform-specific behavior (`s390` exclusion, arch-dependent `-ERANGE` vs `-EFAULT`).
