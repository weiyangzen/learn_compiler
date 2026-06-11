# Research: sources/bpf-next/mm/kmsan/Makefile

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmsan/Makefile`
Purpose: build rules for the KMSAN runtime and its tests.

Important symbols/configuration:
- Runtime objects: `core.o instrumentation.o init.o hooks.o report.o shadow.o`.
- Global disables: `KMSAN_SANITIZE := n`, `KCOV_INSTRUMENT := n`, `UBSAN_SANITIZE := n`.
- `CC_FLAGS_KMSAN_RUNTIME`: disables stack protector, optionally conserve-stack, and branch profiling.
- `CFLAGS_REMOVE_*.o = $(CC_FLAGS_FTRACE)`: strips ftrace from runtime objects to avoid recursion.
- Test hook: `obj-$(CONFIG_KMSAN_KUNIT_TEST) += kmsan_test.o`; the test object is explicitly sanitized with `KMSAN_SANITIZE_kmsan_test.o := y`.

Dependencies:
- Kbuild feature checks via `cc-option` and `cc-disable-warning`.

Integration role:
- Ensures the runtime itself stays minimally instrumented by other debug/profiling tools, which is essential because KMSAN code manipulates metadata and may re-enter instrumented paths.
- Separately opts the KUnit test file into KMSAN instrumentation.

Risks:
- Wrong instrumentation/ftrace settings would likely create recursive sanitizer entry or false positives in the runtime itself.
- The test build intentionally suppresses `uninitialized` warnings; static compiler diagnostics are not expected to validate those tests.

Study notes:
- This file explains many design constraints seen in `.c` files: runtime code assumes it can call low-level helpers without being re-instrumented.
- The deliberate contrast is runtime unsanitized, tests sanitized.
