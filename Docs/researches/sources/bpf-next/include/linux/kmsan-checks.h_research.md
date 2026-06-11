# Research: sources/bpf-next/include/linux/kmsan-checks.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kmsan-checks.h`
- Purpose: one-off annotation/check API for KMSAN, focused on poisoning, unpoisoning, checking, and metadata propagation around non-instrumented copies.
- Important symbols/config: `CONFIG_KMSAN` gates real functions. Key helpers are `kmsan_poison_memory()`, `kmsan_unpoison_memory()`, `kmsan_check_memory()`, `kmsan_copy_to_user()`, and `kmsan_memmove()`.
- Integration role: subsystems call these when assembly or other non-instrumented paths would otherwise bypass KMSAN’s shadow/origin propagation.
- Risks/study notes: the comments distinguish true userspace copies from compat/kernel-space destinations. The fallback stubs are fully silent, so annotations are harmless in non-KMSAN builds.
