# Research: sources/bpf-next/kernel/fail_function.c

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

## `sources/bpf-next/kernel/fail_function.c`
Purpose: debugfs-driven function-level fault injection using kprobes to override function return values at selected injectable symbols.

Important symbols/configuration:
- `struct fei_attr`: one injected function entry, storing the `kprobe`, configured return value, and list linkage.
- `fei_fault_attr`: shared fault-injection policy state used by `should_fail()`.
- `adjust_error_retval()`: validates/coerces configured return values against the target function’s injectable error type.
- `fei_kprobe_handler()`: pre-handler that overrides execution with an immediate return when failure injection triggers.
- Debugfs interface: `fail_function/inject` for add/remove/list management and per-symbol `retval` files.

Dependencies/integration:
- Depends on `error-injection.h` metadata (`within_error_injection_list()`, `get_injectable_error_type()`), kallsyms name lookup, kprobes, and debugfs.
- Uses a dummy post-handler to disable kprobe jump optimization because optimized probes cannot support execution-path override.

Risks:
- Only symbols marked injectable are allowed; otherwise writes fail with `-ERANGE`, which protects arbitrary function hijacking.
- `retval` writes can race with attribute removal, so getters/setters revalidate membership in `fei_attr_list` under `fei_lock`.
- Symbol selection is by current kallsyms name; module unload/reload or symbol changes outside this file could affect operational expectations.

Study notes:
- The user interface is intentionally simple: write a symbol name to add, `!symbol` to remove one, blank/whitespace to remove all.
- The core behavior is “return early with a synthetic value,” not arbitrary fault scripting; type-aware validation is the main safety mechanism visible here.
