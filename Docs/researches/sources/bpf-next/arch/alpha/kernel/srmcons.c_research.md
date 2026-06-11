# Research: sources/bpf-next/arch/alpha/kernel/srmcons.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/srmcons.c`
- SRM callback-backed console and TTY driver used for early/full firmware-console I/O on Alpha.
- Important symbols: singleton state `srmcons_singleton`, `srmcons_callback_lock`, timer-driven polling via `srmcons_receive_chars`, write path `srmcons_do_write`, console registration helpers `register_srm_console`/`unregister_srm_console`.
- Dependencies/integration: relies on SRM callbacks `callback_getc`, `callback_puts`, `callback_open_console`, `callback_close_console`; boot code in `setup.c` conditionally registers it before the normal console stack is up.
- Risks/study notes: receive path is polling/timer-based, not interrupt-driven; write path inserts `\r` before `\n` manually; console registration state is global and single-device only; lock ordering around callback access and tty port state is delicate.
