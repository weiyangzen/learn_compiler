# Research: sources/bpf-next/drivers/comedi/drivers/ni_tio.h

Source group: `group-001211-7228363baf41`
Grouped report: `Docs/researches/groups/group-001211-7228363baf41_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_tio.h`
Purpose: public interface for the NI GPCT support layer. Important symbols/config: `enum ni_gpct_register` defines the logical register namespace used by all backends, `enum ni_gpct_variant` selects e-series/m-series/660x behavior, `struct ni_gpct` stores per-counter runtime state, and `struct ni_gpct_device` owns callback hooks, cached registers, counter array, locking, and routing tables.

Integration role: consumers include board drivers and `ni_tiocmd.c`; the header exposes construction/destruction, insn handlers, command support entry points, interrupt/DMA helpers, and routing APIs. Risks/study notes: `regs` is a software shadow indexed as `[num_chips][NITIO_NUM_REGS]`, so correct chip/counter indexing is central; ABI stability depends on the register enum ordering matching backend register maps.
