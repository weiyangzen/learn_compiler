# Research: sources/bpf-next/lib/error-inject.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/error-inject.c`
- Purpose: builds and exposes the whitelist of functions that may be safely overridden by error-injection mechanisms.
- Important symbols/config: global `error_injection_list`, `within_error_injection_list()`, `get_injectable_error_type()`, `populate_error_injection_list()` from `_error_inject_whitelist` linker markers, plus module notifier support and a debugfs `list` seqfile.
- Dependencies/integration: depends on kallsyms size lookup, text-address validation, module lifecycle events, and `DEFINE_SEQ_ATTRIBUTE(ei)` for readout.
- Risks/study notes: population is best-effort and may end early on allocation failure, lookups are linear under a mutex, and module entries are tracked with `priv == mod` for unload cleanup.
