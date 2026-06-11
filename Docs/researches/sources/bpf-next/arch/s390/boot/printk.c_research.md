# Research: sources/bpf-next/arch/s390/boot/printk.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/printk.c`
- Purpose: minimal early printk implementation with ring buffer, loglevel filtering, optional timestamps, and decompressor-symbol resolution for `%pS`.
- Important symbols: bootdata `boot_rb`, `boot_rb_off`, `boot_earlyprintk`, `bootdebug_filter`, `bootdebug`; formatter helpers `as_hex`, `as_dec`, `strpad`, `findsym`, `strsym`; `boot_printk()` supports `%s`, `%pS`, `%d/%i/%u/%x`, width and limited length modifiers; `boot_rb_dump()` replays buffered messages.
- Dependencies/integration: emits through `sclp_early_printk`, uses linker-provided `_decompressor_syms_start/end`, and stores messages for post-mortem boot diagnostics.
- Risks/study notes: formatting support is intentionally narrow; unsupported specifiers bail out early. Ring buffer is overwrite-on-wrap and stores NUL-separated entries, so message boundaries matter.
