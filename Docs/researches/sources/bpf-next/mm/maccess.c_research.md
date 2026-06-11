# Research: sources/bpf-next/mm/maccess.c

Source group: `group-004004-6f1d19efd38f`
Grouped report: `Docs/researches/groups/group-004004-6f1d19efd38f_research.md`

## `sources/bpf-next/mm/maccess.c`

- Purpose: Implements fault-suppressed copies and string operations for kernel and user memory, intended for contexts where faults must not be taken.
- Key APIs: `copy_from_kernel_nofault()`, `copy_to_kernel_nofault()`, `strncpy_from_kernel_nofault()`, `copy_from_user_nofault()`, `copy_to_user_nofault()`, `strncpy_from_user_nofault()`, `strnlen_user_nofault()`, and `__copy_overflow()`.
- Important mechanics: operations wrap access in `pagefault_disable()/pagefault_enable()` and use low-level `__get_kernel_nofault` / `__put_kernel_nofault` or inatomic uaccess helpers. The copy loops optimize by alignment (`u64`, `u32`, `u16`, `u8`) when unaligned access is inefficient.
- Configuration/hooks: weak hook `copy_from_kernel_nofault_allowed()` lets architectures/policies reject ranges with `-ERANGE`. Sanitizer integration includes `kmsan_check_memory()` on kernel reads and `instrument_write()` on kernel writes.
- Dependencies: relies on uaccess primitives, architecture fault helpers, pagefault control, and string/uaccess routines already tolerant of disabled faults.
- Integration role: small but widely reusable support code for diagnostics, probing, tracing, and other low-level paths needing best-effort memory access without taking faults.
- Risks: these helpers can still return partial-failure states only as `-EFAULT`; callers must not assume data validity on error. `strncpy_from_*_nofault()` explicitly NUL-terminates destination on fault/truncation, which affects exact byte-count expectations.
- Study notes: distinction is kernel-vs-user source/destination and whether access checking is done via `copy_from_kernel_nofault_allowed()`, `__access_ok()`, or `access_ok()`. This file is intentionally narrow and mostly about safe wrappers around arch primitives.
