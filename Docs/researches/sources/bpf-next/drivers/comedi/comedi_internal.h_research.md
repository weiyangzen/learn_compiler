# Research: sources/bpf-next/drivers/comedi/comedi_internal.h

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/comedi/comedi_internal.h`
- Purpose: private header for cross-file Comedi core interfaces.
- Important symbols: forward declarations for core structs; prototypes for buffer helpers, range ioctl helper, board/subdevice minor allocation, attach/detach paths, event/cancel helpers, and exported module-parameter globals.
- Configuration dependencies: `CONFIG_PROC_FS` controls whether `comedi_proc_init()` / `comedi_proc_cleanup()` are real declarations or empty inline stubs.
- Integration role: glue layer between `comedi_fops.c`, `comedi_buf.c`, `drivers.c`, and optional `proc.c`.
- Risks: this is purely declarative, so lifetime/locking contracts are implicit rather than encoded in types; several “internal” helpers have subtle preconditions that must be learned from implementation sites.
- Study notes: this header is a good map of subsystem boundaries, especially which functions are expected to be shared across multiple core translation units.
