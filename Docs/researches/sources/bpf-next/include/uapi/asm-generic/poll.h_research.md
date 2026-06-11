# Research: sources/bpf-next/include/uapi/asm-generic/poll.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/poll.h`
- Purpose: generic poll/epoll-compatible event bit definitions plus `struct pollfd`.
- Important symbols/config: standard `POLL*` bits, optional guards for arch overrides, and internal-ish flags `POLLFREE`/`POLL_BUSY_LOOP` cast to `__poll_t`.
- Dependencies/integration: UAPI for `poll(2)` consumers and drivers returning poll masks.
- Risks/study notes: not all flags are standardized across Unix variants; the comments say so explicitly.
