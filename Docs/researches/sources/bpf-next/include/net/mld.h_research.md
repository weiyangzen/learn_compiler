# Research: sources/bpf-next/include/net/mld.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mld.h`
Purpose: protocol structure and helper definitions for IPv6 Multicast Listener Discovery v1/v2. Important symbols are `mld_msg`, `mld2_grec`, `mld2_report`, `mld2_query`, response-code/QQIC floating-point decode macros, queue sizing constants, and `mldv2_mrc()` helper. Dependencies are IPv6 and ICMPv6 headers; integration role is low-level wire-format support for MLD control handling. Risks/study notes: the bitfield layout in `mld2_query` is endianness-sensitive; `mldv2_mrc()` implements RFC3810 encoded timing rules and is a likely place to verify against spec edge cases.
