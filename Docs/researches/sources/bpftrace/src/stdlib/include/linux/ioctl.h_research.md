# Research: sources/bpftrace/src/stdlib/include/linux/ioctl.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/ioctl.h`
- Purpose: thin forwarding header for ioctl encoding macros.
- Important symbols: none defined locally; includes `asm/ioctl.h`.
- Dependencies: arch-specific ioctl bit-layout definitions in `asm/ioctl.h`.
- Integration role: stable include path for `_IO`, `_IOR`, `_IOW`, `_IOWR` style macros used elsewhere, including `perf_event.h`.
- Risks/study notes: the ABI encoding details live entirely in the asm header.
