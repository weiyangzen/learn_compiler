# Research: sources/bpf-next/mm/kmsan/report.c

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmsan/report.c`
Purpose: KMSAN report formatting, origin pretty-printing, tainting, and optional panic behavior.

Important symbols/configuration:
- Global lock: `kmsan_report_lock` serializes report output.
- Module parameter: `kmsan.panic` via `panic_on_kmsan`, exported for test control.
- Stack-frame filtering: `get_stack_skipnr()` hides `__msan_*` and `kmsan_*` runtime frames.
- Local description formatting: `pretty_descr()` strips Clang-generated local descriptors to the variable name.
- Origin renderer: `kmsan_print_origin()` handles three cases:
  - local alloca origins,
  - chained store origins,
  - ordinary creation stack.
- Main report entry: `kmsan_report()` selects bug type by reason plus UAF bit, prints stack and origin, emits range/address/usercopy details, taints kernel, and may panic.

Dependencies:
- Console/logging, stack depot/fetch, stacktrace printing, user access guards, KMSAN internal helpers.

Integration role:
- Consumes origin handles created in `core.c`/`instrumentation.c`.
- Produces stable human-facing diagnostics that tests partially assert against.
- Encodes the mapping from sanitizer reason to bug class strings:
  - `uninit-value` / `use-after-free`
  - `kernel-infoleak` / `kernel-infoleak-after-free`
  - `kernel-usb-infoleak` / `kernel-usb-infoleak-after-free`

Risks:
- Reporting runs under runtime guard and raw spinlock; any code called here must stay simple and non-recursive.
- The local variable description path trusts compiler-emitted descriptor layout.
- Origin-chain truncation is explicit when max depth is reached.

Study notes:
- This file explains why tests search for `BUG: KMSAN:` headers and symbol names.
- `current->kmsan_ctx.depth` is an extra suppression gate distinct from `kmsan_in_runtime()`.
