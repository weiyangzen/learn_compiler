# Research: sources/bpf-next/drivers/tty/hvc/hvc_rtas.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvc_rtas.c`
- Purpose: RTAS-backed HVC implementation for Power systems.
- Important symbols/configuration: singleton cookie `hvc_rtas_cookie`, cached RTAS tokens `rtascons_put_char_token`/`rtascons_get_char_token`, static device pointer `hvc_rtas_dev`.
- Dependencies: RTAS token lookup and `rtas_call()`, plus HVC core instantiate/alloc APIs.
- Integration role: `console_initcall` makes `hvc0` the preferred early console; `device_initcall` later allocates the tty-capable HVC device.
- Risks and study notes: hard dependency on both RTAS services being present; singleton enforcement via `BUG_ON(hvc_rtas_dev)`; pure polling backend with no notifier/flow-control hooks.
