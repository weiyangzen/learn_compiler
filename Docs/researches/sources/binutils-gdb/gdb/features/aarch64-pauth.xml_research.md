# Research: sources/binutils-gdb/gdb/features/aarch64-pauth.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-pauth.xml`
Purpose: XML source for AArch64 pointer-authentication masks. Important symbols/config: feature `org.gnu.gdb.aarch64.pauth`, registers `pauth_dmask` and `pauth_cmask`. Dependencies/integration: authoritative source for compiled descriptions and remote negotiation. Risks/study: sparse schema means consumers must already know how to interpret mask bits.
