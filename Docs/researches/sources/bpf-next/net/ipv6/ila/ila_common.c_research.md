# Research: sources/bpf-next/net/ipv6/ila/ila_common.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/ila/ila_common.c`
- Purpose: common ILA locator rewrite and checksum-adjustment logic used by data-path hooks.
- Important symbols: `ila_init_saved_csum()` precomputes locator diff when both old/new locators are known; `ila_csum_adjust_transport()` updates TCP/UDP/ICMPv6 transport checksums after destination rewrite; `ila_csum_do_neutral_fmt()` / `_nofmt()` adjust identifier-embedded checksum compensation; `ila_update_ipv6_locator()` is the main rewrite entry point.
- Dependencies: IPv6 header access, checksum replacement helpers, transport-header structures, ILA structs/constants from `ila.h` and UAPI.
- Integration role: this is the packet mutation core behind ILA translation, encapsulating checksum policy modes and the final locator overwrite.
- Risks: behavior depends heavily on `csum_mode`; formatted-address mode toggles the checksum-neutral bit and rewrites an embedded adjust field, so incorrect caller assumptions about address formatting could corrupt packets.
- Study notes: compare the three checksum modes in `ila_update_ipv6_locator()`; the rest of the file exists mainly to support those branches.
