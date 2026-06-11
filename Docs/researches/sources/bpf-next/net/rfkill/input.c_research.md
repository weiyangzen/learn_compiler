# Research: sources/bpf-next/net/rfkill/input.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rfkill/input.c`
- Purpose: input-layer bridge that translates key/switch events into rfkill global or per-type operations with rate limiting.
- Important symbols/configuration: module param `master_switch_mode` selects `unlock`, `restore`, or `unblock all` semantics for `SW_RFKILL_ALL`; delayed work `rfkill_op_work` serializes operations; per-type pending/state bitmaps coalesce repeated toggle requests.
- Dependencies: input subsystem, `rfkill.h` core helpers, delayed work, and global EPO state.
- Integration role: optional policy layer for keyboard/hardware switch events; feeds only the public rfkill core APIs.
- Risks: toggles are coalesced and rate-limited, so rapid keypresses may intentionally compress state changes; EPO state blocks normal toggles.
- Study notes: `rfkill_start()` samples initial `SW_RFKILL_ALL` switch state when an input device is attached.
