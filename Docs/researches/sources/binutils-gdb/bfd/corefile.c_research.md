# Research: sources/binutils-gdb/bfd/corefile.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/corefile.c`
Purpose: generic public-facing core-file query helpers and default executable/core matching logic. Important symbols: `bfd_core_file_failing_command`, `bfd_core_file_failing_signal`, `bfd_core_file_pid`, `core_file_matches_executable_p`, and `generic_core_file_matches_executable_p`; all validate `bfd->format` and dispatch through `BFD_SEND` vtable hooks. Dependencies/integration: relies on `bfd.h`/`libbfd.h` core-backend methods and `filename_cmp`; this is the common shim used by format-specific core readers. Risks/study notes: the generic matcher intentionally returns `true` on uncertainty to suppress false warnings, so callers should not treat success as proof of identity.
