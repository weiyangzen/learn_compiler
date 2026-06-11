# Research: sources/bpf-next/lib/test_fortify/test_fortify.h

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/test_fortify.h`
- Purpose: shared fixture for all fortify compile tests, defining common objects and a `do_fortify_tests()` function that executes a file-provided `TEST` macro.
- Important symbols: `__BUF_SMALL`, `__BUF_LARGE`, `struct fortify_object`, literals `LITERAL_SMALL/LARGE`, global buffers `small`, `large`, `instance`, `size`, and `do_fortify_tests()`.
- Dependencies/config: includes `linux/string.h`, `slab.h`, `printk.h`; expects each testcase file to define `TEST` before inclusion.
- Integration role: centralizes object sizes so individual test files can stay one-line small and still compile into standalone translation units.
- Risks/study notes: globals are not `static`, but each test is built separately so ODR/link collisions are irrelevant here. The core trick is macro injection plus known-sized objects.
