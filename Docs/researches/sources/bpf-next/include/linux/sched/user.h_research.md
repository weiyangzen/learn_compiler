# Research: sources/bpf-next/include/linux/sched/user.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/user.h`
Purpose: per-UID kernel resource accounting structure and helpers. It defines `struct user_struct`, lookup/allocation APIs, and the global root user.
Key symbols: `user_struct` fields for refcounting, epoll watches, unix inflight FDs, pipe buffer pages, locked VM, ratelimit state; `find_user()`, `alloc_uid()`, `get_uid()`, `free_uid()`, `INIT_USER`.
Integration / risks / study notes: the structure is heavily config-shaped, so memory layout varies with enabled subsystems. It is a scheduler-adjacent resource owner object rather than direct scheduling policy state.
