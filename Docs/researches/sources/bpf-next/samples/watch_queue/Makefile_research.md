# Research: sources/bpf-next/samples/watch_queue/Makefile

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/watch_queue/Makefile`
- Purpose: builds the `watch_test` userspace sample.
- Important configuration: `userprogs-always-y += watch_test`; `userccflags += -I usr/include` ensures exported UAPI headers are found.
- Dependencies/integration: uses the kernel samples userspace infrastructure and installed `linux/watch_queue.h` / `linux/keyctl.h`.
- Risks/study notes: nothing complex here; buildability mainly tracks whether the tree exports watch queue UAPI.
