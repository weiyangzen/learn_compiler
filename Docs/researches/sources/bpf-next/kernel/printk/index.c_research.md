# Research: sources/bpf-next/kernel/printk/index.c

Source group: `group-003925-f2082893e5d8`
Grouped report: `Docs/researches/groups/group-003925-f2082893e5d8_research.md`

## `sources/bpf-next/kernel/printk/index.c`
- Purpose: exposes printk format metadata to userspace through `debugfs/printk/index/*`, one file per module plus `vmlinux`.
- Data source:
  - Built-in kernel entries come from linker ranges `__start_printk_index[]` / `__stop_printk_index[]`.
  - Module entries come from `struct module` fields `printk_index_start` and `printk_index_size` when `CONFIG_MODULES=y`.
- Core seq_file pipeline:
  - `pi_get_entry()` resolves an entry by logical position.
  - `pi_start()` emits a header via `SEQ_START_TOKEN`.
  - `pi_show()` prints `<level/flags> file:line function "format"` and uses `printk_parse_prefix()` to strip inline printk prefixes from format strings.
  - `seq_escape_printf_format()` escapes special characters for safe textual export.
- `pi_init()` creates `debugfs/printk/index`, registers a module notifier, and creates the initial `vmlinux` file; it runs at `postcore_initcall`, after `debugfs` core is expected up.
- Module integration: `pi_module_notify()` creates/removes per-module files on `MODULE_STATE_COMING` and `MODULE_STATE_GOING`.
- Dependencies: `debugfs`, `seq_file`, module notifier APIs, `internal.h` for `enum printk_info_flags` and `printk_parse_prefix()`, and the linker/module-provided `struct pi_entry` layout from elsewhere.
- Risk/study note: this is introspection/debug tooling only, but it exports source file, line, function, and format data. It depends on the indexing sections being correctly emitted by the build; otherwise the debugfs view is empty or incomplete.
