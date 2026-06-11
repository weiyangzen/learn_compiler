# Research: sources/bpf-next/lib/kasprintf.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kasprintf.c`
- Purpose: allocate formatted strings in kernel memory, with an optimization for constant strings.
- Important symbols/config: `kvasprintf`, `kvasprintf_const`, `kasprintf`; `kvasprintf()` double-calls `vsnprintf()` and warns if sizes differ.
- Dependencies: slab allocators, string formatting, `kstrdup_const`/`kfree_const`.
- Integration role: standard convenience API used across the kernel for dynamic string assembly.
- Risks: double-formatting means formatters with inconsistent behavior would trigger `WARN`; `kvasprintf_const()` mutates `va_list` when handling `"%s"` specially, so callers must pass it in the normal one-shot style.
- Study notes: `kvasprintf_const()` can avoid allocation/copy when `fmt` or the sole `%s` argument is in rodata.
