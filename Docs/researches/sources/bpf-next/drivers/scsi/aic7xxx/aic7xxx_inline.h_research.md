# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_inline.h

Source group: `group-003174-0d01ed56e186`
Grouped report: `Docs/researches/groups/group-003174-0d01ed56e186_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_inline.h`
Purpose: small shared header exposing the inline/public core entry points used across OS-specific code without re-declaring the entire driver surface.

Important symbols/configuration:
- Declares sequencer control API: `ahc_is_paused()`, `ahc_pause()`, `ahc_unpause()`.
- Declares low-level utility and queue primitives used elsewhere: `ahc_fetch_transinfo()`, register-width accessors, SCB allocation/lookup/queueing, `ahc_sync_sglist()`, `ahc_intr()`.
- Only true inline here is `ahc_name()`, a trivial accessor returning `ahc->name`.

Dependencies/integration role:
- Depends on prior visibility of `struct ahc_softc`, `struct scb`, `struct ahc_tmode_tstate`, and SCSI sense structures from other headers.
- Acts as a narrow API boundary between this core implementation and OS/platform modules that need to drive interrupts, DMA sync, SCB ownership, or register access.

Risks:
- Despite the filename, most entries are prototypes, not inline definitions; consumers still rely on `aic7xxx_core.c` for behavior.
- The header exposes raw register access helpers directly, so callers can bypass higher-level sequencing if used carelessly.
- Minimal abstraction means type/layout changes in core structs can ripple widely.

Study notes:
- Treat this as the “import surface” for the core file: every non-static symbol listed here is implemented in `aic7xxx_core.c`.
- `ahc_name()` is the only behavior here; everything else documents which core routines are intended for cross-file reuse.
