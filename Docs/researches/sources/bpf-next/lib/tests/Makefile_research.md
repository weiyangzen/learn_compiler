# Research: sources/bpf-next/lib/tests/Makefile

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/Makefile`
- Purpose: build manifest for `lib/tests` KUnit and library selftest objects.
- Important symbols/config: every object is gated by `obj-$(CONFIG_...)`; per-object flags disable specific warnings or plugins, e.g. `CFLAGS_fortify_kunit.o`, `CFLAGS_printf_kunit.o`, `CFLAGS_test_fprobe.o`.
- Dependencies: standard kernel kbuild conventions; `module/` is included only with `CONFIG_TEST_RUNTIME_MODULE`.
- Integration role: this is the registration point that makes each test file part of the kernel build when its config is enabled.
- Risks: build behavior is partly encoded in per-target flags, so compiler-version quirks are being worked around here; missing or wrong `CONFIG_*` settings silently exclude tests.
- Study notes: `test_xarray.c` is outside this directory and not listed here, so its build plumbing lives elsewhere.
