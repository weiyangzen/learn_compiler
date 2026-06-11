# Research: sources/bpf-next/drivers/s390/char/sclp_con.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_con.c`
- Purpose: SCLP line-mode console backend for printk/console output buffering and flush-on-panic/reboot behavior.
- Important symbols/config: page pool `sclp_con_pages`, output queue `sclp_con_outqueue`, current buffer `sclp_conbuf`, `sclp_console_write()`, `sclp_conbuf_emit()`, timer-based delayed flush, and console registration in `sclp_console_init()`.
- Dependencies/integration: built on `sclp_rw.c` buffer formatting/emission, `sclp_sync_wait()`, and `sclp_tty_driver` for console-device association.
- Risks: buffering policy can drop old buffers if `sclp_console_drop` is enabled; writes spin until a page becomes available unless dropping succeeds; panic notifier avoids taking the spinlock if already locked to reduce deadlock risk.
- Study notes: output buffers are pages transformed into `struct sclp_buffer`; timer flushes after 100ms if a newline has not already finalized and emitted the buffer.
