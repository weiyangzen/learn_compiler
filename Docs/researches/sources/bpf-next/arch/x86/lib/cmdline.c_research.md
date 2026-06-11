# Research: sources/bpf-next/arch/x86/lib/cmdline.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/cmdline.c`
Implements kernel command-line option scanners for boolean and `key=value` arguments. Important routines are the internal state machines `__cmdline_find_option_bool()` and `__cmdline_find_option()`, plus public wrappers that optionally fall back to `builtin_cmdline` when `CONFIG_CMDLINE_BOOL` is enabled and `builtin_cmdline_added` is false. Dependencies are small (`setup.h`, `cmdline.h`, `ctype`-like checks). Risk/study note: matching is word-based, bounded by `COMMAND_LINE_SIZE`, and the non-boolean scanner intentionally returns the last occurrence.
