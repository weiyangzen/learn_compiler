# Research: sources/bpf-next/drivers/s390/cio/cio.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/cio.c`
Purpose: low-level common I/O primitives for subchannel start/resume/halt/clear/cancel, SCHIB config commit, interrupt dispatch, and console-specific early paths.

- Important symbols: `cio_start_key()` builds ORBs and issues `ssch`; `cio_cancel_halt_clear()` is the staged recovery helper; `cio_commit_config()` loops on `msch/stsch`; `cio_update_schib()` refreshes cached SCHIB; `do_cio_interrupt()` is the global I/O interrupt handler using per-CPU `cio_irb`.
- Transport mode: `cio_tm_start_key()` and `cio_tm_intrg()` provide TCW/transport-mode variants.
- Dependencies: s390 privileged instructions (`ssch`, `hsch`, `csch`, `xsch`, `msch`, `stsch`, `tsch`, `rsch`), `subchannel` state, debug tracing, IRQ setup, optional CCW console support.
- Integration role: foundational execution/config layer beneath device FSMs, internal CCW requests, CHSC subchannels, and console bring-up.
- Risks: many functions update cached `sch->schib.scsw` optimistically; callers must handle async completion and `-EBUSY`; `cio_start_handle_notoper()` mutates `sch->lpm` on not-oper conditions.
- Study notes: distinguish path masks carefully: `pmcw.lpm`, runtime `sch->lpm`, operational mask `opm`, and function input `lpm`.
