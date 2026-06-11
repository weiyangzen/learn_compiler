# Research: sources/bpf-next/kernel/printk/braille.c

Source group: `group-003925-f2082893e5d8`
Grouped report: `Docs/researches/groups/group-003925-f2082893e5d8_research.md`

## `sources/bpf-next/kernel/printk/braille.c`
- Purpose: parses `console=` braille prefixes and bridges console registration/unregistration into braille-specific helpers.
- `_braille_console_setup(char **str, char **brl_options)` recognizes two command-line forms:
  - `brl,` means braille enabled with empty braille options, then advances `*str` to the remaining serial console spec.
  - `brl=<opts>,...` extracts `brl_options` up to the next comma and rewrites the input string in place by storing `'\0'` at the comma.
- `_braille_register_console()` sets `CON_BRL` on the console and calls `braille_register_console()` only when parsed braille options are present in the matched `console_cmdline`.
- `_braille_unregister_console()` only delegates if `CON_BRL` was set, avoiding unnecessary teardown for normal consoles.
- Dependencies: `console_cmdline.h` for persisted parsed options, `braille.h` for public wrappers, Linux console flags/APIs, and external `braille_register_console()` / `braille_unregister_console()` implementations not shown here.
- Integration role: called from `printk.c` during `console=` parsing and `register_console()` / `unregister_console_locked()`, so braille support is bolted onto the normal console preference pipeline rather than being a separate console discovery path.
- Risk/study note: the parser mutates the boot parameter string in place and requires `brl=` to be followed by a comma-delimited port spec. Missing comma returns `-EINVAL` and emits `pr_err`, so malformed braille console arguments fail early.
