# Research: sources/bpf-next/mm/kmsan/kmsan_test.c

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmsan/kmsan_test.c`
Purpose: KUnit regression suite for KMSAN, validating both expected reports and expected non-reports by observing kernel console output.

Important symbols/configuration:
- Console capture state: `observed` struct with spinlock, `available`, `ignore`, and captured `header`.
- Tracepoint probe: `probe_console()` hooked to `console` tracepoint.
- Expectation helpers: `struct expect_report`, `report_matches()`, macros like `EXPECTATION_UNINIT_VALUE`, `EXPECTATION_USE_AFTER_FREE`, `EXPECTATION_NO_REPORT`.
- Coverage areas include:
  - kmalloc/kzalloc/page/vmalloc/vmap init state,
  - stack/local/parameter propagation,
  - `kmsan_check_memory()`,
  - use-after-free for slab and pages,
  - percpu propagation,
  - printk/user-visible leaks,
  - memcpy/memset metadata behavior,
  - long origin chains,
  - stackdepot roundtrip,
  - `kmsan_unpoison_memory()` parity,
  - `copy_from_kernel_nofault()`.

Dependencies:
- KUnit, printk tracepoint, slab/page/vmalloc APIs, stack depot, percpu ops, string/memory helpers.
- Depends on KMSAN reports being emitted to console and on `panic_on_kmsan` being suppressible during tests.

Integration role:
- Serves as executable documentation for intended sanitizer semantics, especially tricky metadata propagation cases.
- The suite-level init/exit registers/unregisters console tracing and toggles `panic_on_kmsan`.

Risks:
- Matching is based on console text prefixes and symbol names, so formatting or symbolization changes can break tests.
- `observed.ignore` stops after the first relevant line per check; multi-report scenarios require explicit `report_reset()`.
- Some expectations vary by config, notably `CONFIG_KMSAN_CHECK_PARAM_RETVAL`.

Study notes:
- This file is the best place to understand intended behavior around alignment, gap handling, UAF labeling, and public helper semantics.
- The tests around `memcpy` map directly to delicate logic in `core.c:kmsan_internal_memmove_metadata()`.
