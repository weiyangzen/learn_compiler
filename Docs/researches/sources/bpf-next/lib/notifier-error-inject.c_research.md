# Research: sources/bpf-next/lib/notifier-error-inject.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/notifier-error-inject.c`
Purpose: debugfs-backed fault injection for notifier chains.
Important symbols: signed debugfs file ops `fops_errno`; `notifier_err_inject_callback()` maps notifier `val` to a configured negative errno and returns `notifier_from_errno(err)`; `notifier_err_inject_init()` wires notifier block fields and creates per-action `error` files; exported global `notifier_err_inject_dir` is the root debugfs directory.
Dependencies: `debugfs`, `notifier_block`, `module_init/exit`, and the local header-defined `struct notifier_err_inject`.
Integration role: reusable substrate for specific notifier injector modules such as OF reconfig and PM.
Risks: injection is global/module-visible debug behavior; error values are clamped to `[-MAX_ERRNO, 0]`; if action tables are malformed or missing sentinel termination, iteration would be unsafe.
Study notes: data flow is simple: userspace writes `actions/<name>/error`, callback matches `val`, and notifier chain consumers observe an injected failure.
