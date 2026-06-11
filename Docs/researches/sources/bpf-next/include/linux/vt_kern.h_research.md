# Research: sources/bpf-next/include/linux/vt_kern.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vt_kern.h`
Internal VT/console subsystem interface: console allocation/resizing, screen redraw and blanking, font/cmap/unimap operations, VT switching/events, keyboard ioctls, and notifier registration. Important integration points are `vc_allocate()`, `__vc_resize()`, `redraw_screen()`, `vt_event_post()`, `vt_waitactive()`, `register_vt_notifier()`, and the many `vt_do_*` keyboard helpers; `CONFIG_CONSOLE_TRANSLATIONS` heavily changes available functionality by replacing unimap/translation support with stubs. Risks/study notes are subsystem breadth and statefulness: many APIs mutate global console state (`fg_console`, `want_console`, `vt_spawn_con`) and some stubs return success while doing nothing, which matters for feature probing.
