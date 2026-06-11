# Research: sources/bpf-next/drivers/soundwire/bus.h

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/bus.h`
Purpose: internal core SoundWire bus header for shared types, helpers, and subsystem-private function declarations. Important symbols: `struct sdw_msg`, `struct sdw_bpt_section`, `struct sdw_bpt_msg`, runtime port/master/slave structs, helper inlines `sdw_fill_xport_params()` and `sdw_fill_port_params()`, and declarations for discovery, transfer, debugfs, and status helpers. Dependencies: public SoundWire types from kernel headers plus optional `CONFIG_ACPI`/`CONFIG_DEBUG_FS`.

Integration role: defines the contract between core files and vendor drivers, especially transport message shape and runtime stream/port bookkeeping. Study notes: `SDW_MSG_FLAG_READ/WRITE` are internal enum values used by both core and master drivers; `sdw_msg` paging fields (`addr_page1`, `addr_page2`, `page`) are what low-level masters must honor before raw command emission.
