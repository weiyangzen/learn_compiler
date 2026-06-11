# Research: sources/binutils-gdb/gold/freebsd.h

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/freebsd.h`
- Purpose: target-selector variant that recognizes both generic and FreeBSD-flavored BFD names and propagates `ELFOSABI_FREEBSD` into the selected target.
- Important symbols/configuration: `Target_selector_freebsd`, constructor args `machine`, `size`, `is_big_endian`, `bfd_name`, `freebsd_bfd_name`, `emulation`.
- Dependencies: `target.h`, `target-select.h`, `elfcpp::ELFOSABI_FREEBSD`, `strcmp`.
- Integration role: allows one gold target family to accept both normal and FreeBSD object naming/ABI variants while producing correct ELF `EI_OSABI`.
- Risks: selection logic is string-name driven for `do_recognize_by_bfd_name`; wrong BFD naming upstream would bypass FreeBSD OSABI tagging.
- Study notes: `do_recognize` also upgrades the output target if any input object advertises FreeBSD OSABI, so mixed inputs can force the FreeBSD output flavor.
