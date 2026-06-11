# Research: sources/bpf-next/drivers/tty/vt/selection.c

Source group: `group-003393-1cbc52b60d4c`
Grouped report: `Docs/researches/groups/group-003393-1cbc52b60d4c_research.md`

## `sources/bpf-next/drivers/tty/vt/selection.c`
- Purpose: VT text selection/copy/paste implementation, including selection highlighting, word/line expansion, UTF-8 extraction, and bracketed paste emission into the active tty line discipline.
- Important symbols/config:
  - Global state `vc_sel`: selected console, byte buffer, selection bounds, mutex.
  - Rendering helpers: `highlight()`, `highlight_pointer()`, `clear_selection()`.
  - Character extraction: `sel_pos()` chooses Unicode or legacy glyph translation; `store_utf8()` encodes selected code points.
  - Word classification: `inwordLut[]`, `inword()`, user-reloadable via `sel_loadlut()`.
  - Main flows: `set_selection_user()`, `set_selection_kernel()`, `vc_do_selection()`, `paste_selection()`.
- Dependencies:
  - VT screen helpers from `vt.c`: `invert_screen`, `complement_pos`, `screen_glyph[_unicode]`, `vt_do_kdgkbmode`, `mouse_report`, `poke_blanked_console`.
  - TTY line discipline APIs for paste injection.
- Integration role: user-facing `TIOCLINUX` selection support and kernel-internal selection management for console UIs. It bridges screen memory to pasted byte streams.
- Risks:
  - File comments admit incomplete locking; highlight operations can be invoked from scrollback/front paths.
  - `paste_selection()` deliberately interacts with ldisc without global console locking and may block/retry on throttling.
  - Selection buffer content differs between Unicode and non-Unicode console mode.
- Study notes: selection coordinates are screen-memory byte offsets, not cell indices; many helpers step by `2` because glyph/attribute cells are 2 bytes in the legacy buffer.
