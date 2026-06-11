# Research: sources/bpf-next/lib/strncpy_from_user.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/strncpy_from_user.c`
- Purpose: copy a NUL-terminated string from userspace into kernel memory while returning the copied length and tolerating faults.
- Important symbols: internal `do_strncpy_from_user()` and exported `strncpy_from_user()`.
- Dependencies/config: user access primitives (`unsafe_get_user`, masked/user read access windows), KASAN/object-size checks, `should_fail_usercopy()`, `TASK_SIZE_MAX`, and word-at-a-time zero detection.
- Integration role: standard kernel ingress helper for stable user-string copies; preferred over length-probing APIs because it copies and validates in one pass.
- Risks: the fast aligned path intentionally masks bytes after the terminating NUL before storing, to avoid post-NUL garbage becoming observable in opaque consumers like BPF map keys. Fault behavior may leave partial data in `dst`.
- Study notes: the two limits matter: `count` is caller-requested maximum, `max` is address-space accessible range. Error handling distinguishes “truncated by count” from true address fault.
