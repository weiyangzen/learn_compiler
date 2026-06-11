# Research: sources/bpf-next/drivers/tty/hvc/hvsi_lib.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvsi_lib.c`
- Purpose: reusable HVSI protocol library used by newer HVC backends (`hvc_opal`, `hvc_vio`) instead of duplicating `hvsi.c`.
- Important symbols/configuration: `hvsi_send_packet()`, handshake helpers `hvsi_start_handshake()`/`hvsilib_establish()`, modem-control helpers `hvsilib_read_mctrl()`/`hvsilib_write_mctrl()`, parser state in `hvsi_priv`.
- Dependencies: caller-supplied `get_chars`/`put_chars`, `hvsi_priv` definition from `asm/hvsi.h`, HVC lock discipline in callers, and HVC hangup semantics (`-EPIPE` on lost establishment).
- Integration role: abstracts packet parsing, establishment, close, DTR/CD handling, and tty association so backend files only supply transport and notifier wiring.
- Risks and study notes: `hvsi_send_packet()` explicitly assumes transport writes succeed in practice; establishment/read-mctrl are polling loops with millisecond sleeps; carrier loss on non-console sessions triggers protocol close rather than passive state update.
