## `sources/bpf-next/kernel/trace/trace_events.c`
Core ftrace event lifecycle and tracefs plumbing for kernel trace events. This file owns global event state (`event_mutex`, `ftrace_events`, generic/common field lists, slab caches), registers event calls, materializes per-`trace_array` `trace_event_file` objects, and exposes the tracefs control surface (`available_events`, `set_event`, per-event `enable`/`filter`/`trigger`/`format`, subsystem `enable`/`filter`, PID filter files, header files).

Important symbols and configuration:
- Field metadata: `trace_define_field()`, `trace_define_field_ext()`, `trace_find_event_field()`, `trace_event_get_offsets()`, `trace_define_generic_fields()`, `trace_define_common_fields()`.
- Print safety validation: `test_event_printk()` parses `call->print_fmt` to reject unsafe `%p*` dereferences unless the pointer clearly resolves into event-owned data (`REC->...`, `__get_dynamic_array*`, sockaddr helpers). It also marks string fields needing runtime validation with `TRACE_EVENT_FL_TEST_STR`.
- Runtime recording: `trace_event_buffer_reserve()` reserves ring-buffer space and consults PID filters; `trace_event_reg()` binds/unbinds tracepoints and optional perf probes.
- Enable state machine: `__ftrace_event_enable_disable()` handles hard enable/disable, soft-disable reference counting (`sm_ref`), command/TGID side recording, and tracepoint registration. This is the key transition function for event state.
- PID filtering: `trace_event_follow_fork()`, sched-switch/wakeup probes, `event_pid_write()`, `__ftrace_clear_event_pids()` maintain per-CPU `ignore_pid` and RCU-protected allow/deny PID lists.
- Tracefs integration: seq/file ops for listing enabled events, active filters, active triggers, event format rendering, subsystem controls, and `eventfs_create_*()` directory creation.
- Dynamic/module paths: `trace_add_event_call()`, `trace_remove_event_call()`, `trace_module_add_events()`, `trace_module_remove_events()`, module-load cache (`cache_mod()`), and `module_strings` for freeing rewritten field-type strings on module unload.
- Boot/init paths: boot params `trace_event=` and `trace_trigger=`, early descriptors via `__trace_early_add_events()`, two-phase `early_enable_events()` for syscall tracepoints, and init entry points `trace_event_init()`, `event_trace_init()`. Optional startup tests are gated by `CONFIG_EVENT_TRACE_STARTUP_TEST`; dynamic-ftrace-triggered event toggles are gated by `CONFIG_DYNAMIC_FTRACE`.

Dependencies and integration role:
- Depends on ring buffer/tracing core, eventfs/tracefs, tracepoint registration, scheduler tracepoints, perf hooks, RCU, module notifier hooks, and filter/trigger helpers from adjacent tracing code.
- Serves as the glue between statically or dynamically registered `trace_event_call` definitions and user/kernel control paths that enable, filter, trigger, format, or remove those events.

Risks and study notes:
- Concurrency is central: `event_mutex`, `trace_types_lock`, `trace_event_sem`, RCU pointer swaps, and `tracepoint_synchronize_unregister()` all protect different lifetimes; bugs here become UAF or stale-pointer issues.
- `test_event_printk()` is heuristic, not a proof of safety; it catches common bad `%p*` uses but intentionally is not a full parser.
- Soft-disable mode is subtle: an event can stay registered while logically disabled, so callers must distinguish `EVENT_FILE_FL_ENABLED` from `EVENT_FILE_FL_SOFT_DISABLED`.
- Early-boot enablement is special for syscall events because refcount-driven registration must hit zero before re-enable; the explicit disable-all then enable-all pass is there to avoid a latent “enabled but inert” state.

## `sources/bpf-next/kernel/trace/trace_events_filter.c`
Generic event-filter compiler/runtime for trace events. It parses filter strings into a compact short-circuit “program” (`struct prog_entry[]`), assigns type-specific predicate evaluators, installs filters on individual events or whole subsystems, and evaluates filters quickly at trace time through `filter_match_preds()`.

Important symbols and configuration:
- Syntax model: operator table `ops[]` and `enum filter_op_ids` support glob/equality/ordering/bit-and; `filter_parse_error` captures user-facing parse diagnostics.
- Predicate IR: `struct filter_pred` stores resolved field metadata, operator, constant(s), optional regex or cpumask, and selected evaluator `fn_num`.
- Program compiler: `predicate_parse()` implements the documented three-pass compile/optimize flow for boolean expressions with `&&`, `||`, `!`, and parentheses. `update_preds()` is the core label/branch rewiring helper.
- Type dispatch: `filter_assign_type()` classifies fields (`FILTER_DYN_STRING`, `FILTER_RDYN_STRING`, `FILTER_STATIC_STRING`, `FILTER_PTR_STRING`, `FILTER_CPUMASK`, etc.); `select_comparison_fn()` chooses integer predicate families by width/signedness.
- Predicate execution: numeric comparators from the `DEFINE_*_PRED` macros, string variants (`filter_pred_string`, `filter_pred_pchar`, `filter_pred_pchar_user`, `filter_pred_strloc`, `filter_pred_strrelloc`), CPU/cpumask variants, `filter_pred_function()` for address-range matching, and `filter_pred_fn_call()` as the dispatcher.
- Regex/glob support: `filter_parse_regex()`, `filter_build_regex()`, and match helpers (`regex_match_full/front/middle/end/glob`) implement simple wildcard semantics on quoted string operands.
- Filter installation/lifetime: `create_filter()`, `apply_event_filter()`, `create_system_filter()`, `apply_subsystem_event_filter()`, with delayed destruction through `delay_free_filter()`/`try_delay_free_filter()` because tracepoint readers may still hold old RCU-visible programs.
- Perf integration under `CONFIG_PERF_EVENTS`: `ftrace_profile_set_filter()` attaches event filters to perf events, with special handling for function tracing (`ip`-only, translated to ftrace filter/notrace regexes).

Dependencies and integration role:
- Consumes field metadata built in `trace_events.c` (`trace_find_event_field()`, field offsets/types/filter classes) and drives event filtering for both tracefs-controlled event files and perf tracepoint users.
- Uses RCU, `trace_buffered_event_enable/disable()`, `kallsyms`, cpumask parsing, nofault string copying, and optional function-tracer integration.

Risks and study notes:
- Parser/compiler correctness matters: precedence, inversion propagation, and branch-target rewrites are compact but nontrivial; the large comment above `predicate_parse()` is the design spec for understanding it.
- String filtering on pointer fields depends on per-CPU scratch buffers plus `strncpy_from_*_nofault()`. Failures quietly turn into “no match,” which is safe but can hide bad pointers.
- Subsystem filter application is intentionally best-effort per event: one subsystem-level request may succeed for some events and replace filters with per-event error strings for others.
- Function-trace perf filters are stricter than general filters: effectively only disjunctions of `ip` equality/inequality predicates can be lowered to ftrace filter/notrace rules.

## `sources/bpf-next/kernel/trace/trace_events_filter_test.h`
Minimal trace-event definition used only by the filter self-tests. It declares `TRACE_SYSTEM test` and a single `TRACE_EVENT(ftrace_test_filter, ...)` with eight integer fields `a`..`h`, straightforward `TP_fast_assign`, and a matching `TP_printk()` format.

Important symbols and configuration:
- `TRACE_EVENT(ftrace_test_filter, ...)` is the test fixture consumed by the startup-test code in `trace_events_filter.c`.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace_events_filter_test` ensure `trace/define_trace.h` generates the corresponding tracepoint code from this local header.
- Guard pattern `!defined(_TRACE_TEST_H) || defined(TRACE_HEADER_MULTI_READ)` follows standard trace-event header conventions.

Dependencies and integration role:
- Depends on the tracepoint/trace-event macro machinery from `<linux/tracepoint.h>` and `<trace/define_trace.h>`.
- Provides a predictable event schema so filter parser/executor self-tests can validate boolean short-circuit behavior and field visitation without relying on unrelated production events.

Risks and study notes:
- This file is intentionally simple; its main value is that the eight scalar fields make it easy to construct truth-table-like filter tests.
- Because it is a generated-trace header, ordering of the include guard section versus the final `#include <trace/define_trace.h>` is ABI/tooling-relevant and should not be rearranged casually.
