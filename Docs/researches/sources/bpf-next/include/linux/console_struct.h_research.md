# Research: sources/bpf-next/include/linux/console_struct.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/console_struct.h`
Purpose: data structures for Linux virtual consoles, especially `vc_data` and related font/state metadata.

- Important symbols: `enum vc_intensity`, `struct vc_state`, `struct vc_font`, `struct vc_data`, `struct vc`, cursor-shape macros, `con_is_visible()`, font size helpers.
- Dependencies: VT types, wait queues, workqueues, tty port, unicode paging dictionaries.
- Integration role: low-level console/VT code and console drivers use this shared state representation for screen buffer management, cursor/font state, parser state, and saved console content.
- Risks: `vc_data` is large and stateful, with several fields marked as low-level-driver-owned or mutable. Buffer/origin/scroll invariants are easy to break.
- Study notes: the detailed scroll/origin ASCII diagram is valuable; it explains how `vc_origin`, `vc_visible_origin`, `vc_screenbuf`, and `vc_scr_end` relate.
