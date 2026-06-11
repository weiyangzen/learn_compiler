# Research: sources/bpf-next/arch/s390/lib/Makefile

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/Makefile`
- Purpose: build manifest for `arch/s390/lib`.
- Important configuration: always builds `delay.o`, `string.o`, `uaccess.o`, `find.o`, `spinlock.o`, `tishift.o`, `csum-partial.o`, and `mem.o`; conditionally builds probe helpers, unwind/module/kprobe selftests, error injection, and `expoline.o`.
- Dependencies: gated by `CONFIG_KPROBES`, `CONFIG_UPROBES`, `CONFIG_S390_KPROBES_SANITY_TEST`, `CONFIG_S390_UNWIND_SELFTEST`, `CONFIG_S390_MODULES_SANITY_TEST`, `CONFIG_FUNCTION_ERROR_INJECTION`, and `CONFIG_EXPOLINE_EXTERN`.
- Integration role: shows which architecture support routines are linked as generic lib symbols versus `obj-y` implementation objects and which selftests are available as modules/tests.
- Risks: `KASAN_SANITIZE_uaccess.o := n` is deliberate; removing it would create false positives due to special user-space address handling.
- Study notes: this Makefile is a good inventory of the low-level s390 support surface and its selftest coverage.
