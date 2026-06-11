# Research: sources/bpf-next/drivers/hid/hid-wiimote.h

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-wiimote.h`
- Purpose: Shared protocol/state header for the wiimote driver family.
- Important symbols: Protocol flag bitmasks (`WIIPROTO_FLAG_*`), request/report IDs in `enum wiiproto_reqs`, device/extension enums, `struct wiimote_state`, `struct wiimote_queue`, `struct wiimote_data`, and module interface `struct wiimod_ops`.
- Dependencies: Pulls in HID/input/LED/power/timer/completion/mutex APIs; exposes conditional debugfs hooks behind `CONFIG_DEBUG_FS`.
- Integration role: ABI between `hid-wiimote-core.c`, `hid-wiimote-modules.c`, and `hid-wiimote-debug.c`. Inline helpers centralize synchronous-command lifecycle (`wiimote_cmd_set`, `*_wait`, `*_complete`, `*_abort`) and raw-request wrapper macros (`wiiproto_req_rreg`, `wiiproto_req_reeprom`).
- Risks: The driver’s correctness depends on strict lock discipline documented only in comments on helpers; misuse of `state.lock` or `state.sync` would race command completion and hotplug transitions. `extension` is a union with only `input`, signaling future extensibility but currently relying on one active extension device at a time.
- Study notes: Read this before the `.c` files; it defines the state machine vocabulary, report mode names, and the separation between core transport and feature modules.
