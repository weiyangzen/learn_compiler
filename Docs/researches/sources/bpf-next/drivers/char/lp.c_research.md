# Research: sources/bpf-next/drivers/char/lp.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/lp.c`
- Purpose: generic parallel-port printer driver built on the parport subsystem, with optional IEEE 1284 status readback and optional console support.
- Important symbols/config: global `lp_table[LP_NO]` holds per-printer state; module/boot params include `parport=` selection and `reset`; low-level access is abstracted through parport macros and helpers like `lp_claim_parport_or_block()`, `lp_negotiate()`, and `lp_check_status()`.
- Core logic: `lp_write()` copies user data into a kernel buffer, claims the parport, negotiates the best mode (`ECP` if supported, else compatibility), writes via `parport_write()`, and handles status/errors, preemption, and nonblocking behavior. `lp_read()` optionally reads printer status/data in nibble mode when `CONFIG_PARPORT_1284` is enabled.
- User/kernel integration: registers a char device on major `LP_MAJOR`, creates `printer` class devices `lpN`, implements a wide legacy ioctl surface (`LP*`, timeout ioctls with compat handling), and can bind `lp0` as a console if the port is safe in interrupt context.
- Dependencies: parport core, IEEE1284 negotiation helpers, legacy `linux/lp.h` ABI, wait queues, compat ioctl plumbing.
- Risks/study notes: legacy driver with many compatibility behaviors and special flags (`LP_ABORT`, `LP_ABORTOPEN`, `LP_CAREFUL`). Error handling mixes polling and interrupt-driven modes, and the interface semantics intentionally preserve old userspace expectations.
