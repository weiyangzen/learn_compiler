# Research: sources/bpf-next/tools/testing/selftests/cgroup/wait_inotify.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/wait_inotify.c`
Purpose: tiny helper that blocks until an `IN_MODIFY` event occurs on a specified cgroup file. Important symbols/config: `-v` flag enables a post-event `read()` of queued `struct inotify_event`s; `fail_message()` prints file-specific fatal errors. Dependencies: inotify, `poll()`, readable target file path, and userspace invocation from broader cgroup tests/scripts. Integration role: synchronization primitive for tests that need to wait for kernel updates to propagate to cgroup files without active polling from shell. Risks: option parsing mutates `argv`/`argc` manually inside the `getopt()` loop, which is unusual and fragile; verbose mode assumes the event queue can be read after a short `usleep(1000)`. Study notes: no decoding of event payloads beyond count, so this is strictly a readiness/wakeup helper.
