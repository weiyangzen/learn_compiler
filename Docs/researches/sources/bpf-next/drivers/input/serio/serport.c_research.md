# Research: sources/bpf-next/drivers/input/serio/serport.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/serio/serport.c`
- Purpose: TTY line discipline (`N_MOUSE`) that turns a serial tty into a `serio` port for higher-level input/serio drivers.
- Important symbols/config: `struct serport` stores tty, waitqueue, current `serio`, decoded `serio_device_id`, spinlock, and lifecycle flags `SERPORT_BUSY/ACTIVE/DEAD`; `serport_ldisc_read()` allocates/registers the `serio` port and then blocks until hangup.
- Dependencies/integration: depends on TTY line-discipline callbacks (`open/close/read/ioctl/receive_buf/hangup/write_wakeup`) and serio helpers (`serio_register_port`, `serio_interrupt`, `serio_drv_write_wakeup`).
- Risks/study notes: only `CAP_SYS_ADMIN` may attach the discipline; `read()` is effectively the session lifetime and returns 0 only after the serio side dies; serial framing/parity flags are mapped into `SERIO_FRAME` / `SERIO_PARITY` before forwarding.
