# Research: sources/bpf-next/fs/iomap/Makefile

Source group: `group-003594-6e330562260b`
Grouped report: `Docs/researches/groups/group-003594-6e330562260b_research.md`

## `sources/bpf-next/fs/iomap/Makefile`
- Purpose: Kbuild rules for the iomap library.
- Important symbols/configuration: `obj-$(CONFIG_FS_IOMAP) += iomap.o`; `iomap-y` always includes `trace.o`, `iter.o`, `buffered-io.o`; `CONFIG_BLOCK` adds direct-I/O, ioend, fiemap, seek, and bio pieces; `CONFIG_SWAP` adds `swapfile.o`; `ccflags-y += -I $(src)` is required for local trace event includes.
- Dependencies: feature-sliced by `CONFIG_FS_IOMAP`, `CONFIG_BLOCK`, and `CONFIG_SWAP`.
- Integration role: shows iomap is a shared library-style subsystem, not a filesystem, and that `bio.c`/`buffered-io.c` are optional pieces under block support.
- Risks: build composition changes materially with config, so symbol availability from `bio.c` assumes block-enabled builds.
- Study notes: useful for understanding which iomap functionality is unconditional versus block-specific.
