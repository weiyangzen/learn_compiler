# Research: sources/bpf-next/drivers/tty/hvc/hvc_vio.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvc_vio.c`
- Purpose: pSeries VIO-backed HVC implementation for `hvterm1` raw consoles and `hvterm-protocol` HVSI consoles.
- Important symbols/configuration: VIO ID table, `struct hvterm_priv`, `hvterm_privs[]`, protocol split `hvterm_raw_ops`/`hvterm_hvsi_ops`, early boot `hvterm_priv0`.
- Dependencies: VIO bus, hypervisor console calls `hvc_get_chars`/`hvc_put_chars`, `hvsilib_*` for HVSI, OF stdout detection, `udbg_*` hooks.
- Integration role: early init binds the boot console from `/chosen/stdout`; runtime VIO probe allocates or reuses per-slot backend state, then creates an HVC tty via `hvc_alloc()`.
- Risks and study notes: HVC `vtermno` here is a logical slot index, while `hvterm_priv.termno` carries the real firmware unit address; raw receive path strips a known hypervisor `\r\0` quirk; slot count is capped by `MAX_NR_HVC_CONSOLES`; old-HVSI compatibility can suppress full HVC registration.
