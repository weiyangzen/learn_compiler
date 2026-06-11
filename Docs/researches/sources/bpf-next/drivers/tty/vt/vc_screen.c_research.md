# Research: sources/bpf-next/drivers/tty/vt/vc_screen.c

Source group: `group-003393-1cbc52b60d4c`
Grouped report: `Docs/researches/groups/group-003393-1cbc52b60d4c_research.md`

## `sources/bpf-next/drivers/tty/vt/vc_screen.c`
- Purpose: implements `/dev/vcs*` character devices for reading/writing virtual console screen contents, including glyph mode, Unicode mode, and optional attribute-prefixed mode.
- Important symbols/config:
  - Minor encoding macros: `console(inode)`, `use_unicode(inode)`, `use_attributes(inode)`.
  - `struct vcs_poll_data` plus VT notifier integration provide `poll()`/`SIGIO` update and deallocation notifications.
  - Size/layout logic: `vcs_size()`, `HEADER_SIZE`, `CON_BUF_SIZE`.
  - Read paths: `vcs_read_buf_uni()`, `vcs_read_buf_noattr()`, `vcs_read_buf()`, `vcs_read()`.
  - Write paths: `vcs_write_buf_noattr()`, `vcs_write_buf()`, `vcs_write()`.
  - Sysfs/device registration: `vcs_init()`, `vcs_make_sysfs()`, `vcs_remove_sysfs()`.
- Dependencies:
  - VT notifier API from `vt.c`.
  - Console lock discipline and screen helpers (`screen_pos`, `vcs_scr_readw/writew`, `vc_uniscr_*`, `update_region`, `vcs_scr_updated`).
  - Character device and sysfs/class infrastructure.
- Integration role: exposes console memory to userspace tools without going through tty streams; also partly supersedes older screendump/selection use cases.
- Risks:
  - Unicode-with-attributes mode is explicitly unsupported.
  - Read/write loops drop and reacquire `console_lock` around user copies, so they must repeatedly revalidate `vc` and size.
  - Poll setup has race-aware logic; wrong handling would leak notifiers or miss events.
- Study notes: distinguish “viewed” vs underlying console origin. `/dev/vcs` can reflect scrollback/visible screen, not just raw backing buffer.
