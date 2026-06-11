# Research: sources/bpf-next/tools/thermal/lib/mainloop.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/lib/mainloop.c`
- Purpose: simple epoll-based event loop abstraction.
- Important symbols: global `epfd`, `exit_mainloop`; `struct mainloop_data`; `mainloop()`, `mainloop_add()`, `mainloop_del()`, `mainloop_init()`, `mainloop_exit()`, `mainloop_fini()`.
- Dependencies: epoll and callback function pointers from `mainloop.h`.
- Integration role: dispatch engine for `thermal-engine` and `thermometer`.
- Risks: `mainloop_add()` allocates `mainloop_data`, but `mainloop_del()` and `mainloop_fini()` never free it, so registrations leak. `mainloop_fini()` closes `epfd` but does not reset it to `-1`.
- Study notes: callback return `> 0` is treated as “stop the loop successfully”.
