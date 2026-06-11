# Research: sources/binutils-gdb/bfd/cisco-core.c

Source group: `group-000088-c1705499372f`
Grouped report: `Docs/researches/groups/group-000088-c1705499372f_research.md`

## `sources/binutils-gdb/bfd/cisco-core.c`
- Purpose: BFD backend for Cisco IOS crash dumps/core files, mapping raw dumps into synthetic sections and exposing a failure signal.
- Important symbols/configuration: `crash_info_locs[]` probe offsets; `CRASH_MAGIC`, `MASK_ADDR`; `crashinfo_external`; `struct cisco_core_struct { int sig; }`; validators `cisco_core_file_validate`, `cisco_core_file_p`; signal extractors `cisco_core_file_failing_signal`; target vectors `core_cisco_be_vec` and `core_cisco_le_vec`.
- Dependencies: generic core-file hooks from BFD, host signal constants, section creation helpers, endian-aware `bfd_get_32`.
- Integration role: format recognizer plus mapper. It scans several fixed offsets for a crash-info pointer, validates magic/version, interprets exception vectors into host signals, then creates `.data`, `.crash`, and `.reg` sections over the dump.
- Risks: format recognition is heuristic and architecture-ambiguous; register block sizing is guessed (`min(remaining, 1024)`); exception-to-signal mapping is mostly 68k-centric by the file’s own comment; malformed offsets are common failure points.
- Study notes: the important behavior is section synthesis and how crash metadata is projected into generic core-file interfaces. The alternating big/little-endian target vectors share the same parser logic.
