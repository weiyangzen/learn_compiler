# Research: sources/bpf-next/kernel/trace/trace_events_filter.c

Source group: `group-003948-ee5c858589fa`
Grouped report: `Docs/researches/groups/group-003948-ee5c858589fa_research.md`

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
