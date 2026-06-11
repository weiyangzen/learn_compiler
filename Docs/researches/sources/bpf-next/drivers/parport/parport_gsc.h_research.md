# Research: sources/bpf-next/drivers/parport/parport_gsc.h

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/parport_gsc.h`
- Purpose: header for the GSC driver defining register offsets, private per-port state, and the inline read/write/control helpers used both directly and through `parport_operations`.
- Important symbols/config: `EPPDATA/EPPADDR/CONTROL/STATUS/DATA` define register layout; `struct parport_gsc_private` caches control register state in `ctr` plus `ctr_writable`. `DELAY_TIME` optionally wraps `gsc_readb/gsc_writeb` with `udelay()`, but defaults to zero.
- Dependencies/integration: binds this backend to GSC bus accessors (`gsc_readb`, `gsc_writeb`) and the generic parport control-bit conventions (`PARPORT_CONTROL_*`). `parport_gsc_write_control()` / `parport_gsc_frob_control()` translate only the standard control bits and keep a software shadow.
- Risks/study notes: several helpers deliberately rely on the soft copy rather than hardware reads, so correctness depends on all writes going through these accessors. The debug warnings around bit `0x20` show an API constraint: callers are supposed to use `data_reverse()` / `data_forward()` instead of raw control writes for direction changes.
