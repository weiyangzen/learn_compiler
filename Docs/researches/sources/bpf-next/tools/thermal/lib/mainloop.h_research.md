# Research: sources/bpf-next/tools/thermal/lib/mainloop.h

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/lib/mainloop.h`
- Purpose: declares the epoll-based mainloop API.
- Important symbols: `mainloop_callback_t` and the lifecycle/add/del functions.
- Integration role: thin shared interface layer.
- Study notes: callbacks receive the fd and opaque user data only; event masks are not exposed.
