# Research: sources/bpf-next/drivers/char/ttyprintk.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/ttyprintk.c`
- Purpose: pseudo-TTY that turns user writes into kernel `printk()` lines, mainly to interleave user-space boot/logging messages with kernel logs.
- Important symbols/config: global `tpk_port`, `tpk_buffer`, `TPK_STR_SIZE`, `TPK_MAX_ROOM`, `TPK_PREFIX`; `tpk_printk()` normalizes CR/LF and fragments long lines with `\`.
- Dependencies/integration: uses TTY core (`tty_driver`, `tty_port`) plus a minimal `console` object so `/dev/ttyprintk` is discoverable as a console-style device; initialized with `device_initcall()`.
- Risks/study notes: buffering is global, not per-open; partial lines flush only on newline/CR or port shutdown; write path is spinlock-protected, so formatting logic must stay cheap and non-sleeping.
