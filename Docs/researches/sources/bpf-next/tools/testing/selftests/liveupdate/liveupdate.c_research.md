# Research: sources/bpf-next/tools/testing/selftests/liveupdate/liveupdate.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/liveupdate/liveupdate.c`
Purpose: kselftest harness coverage for `/dev/liveupdate` basic device semantics and session/file-preservation ioctls.

Important symbols/configuration: `LIVEUPDATE_DEV`; fixture `liveupdate_device`; helpers `create_session()` wrapping `LIVEUPDATE_IOCTL_CREATE_SESSION` and `preserve_fd()` wrapping `LIVEUPDATE_SESSION_PRESERVE_FD`; tests cover open exclusivity, duplicate/distinct session names, memfd preservation, multi-session behavior, unsupported FD rejection, and double-preservation rejection.

Dependencies: `linux/liveupdate.h` ABI structs/ioctl numbers, `memfd_create()`, kselftest harness macros.

Integration role: direct syscall/ioctl conformance test for LUO userspace ABI, especially session namespace uniqueness and preserved-FD lifetime rules.

Risks: tests assume `/dev/liveupdate` exists or skip; contents checks validate only user-visible FD usability, not deeper kernel state; helper returns `-errno`, so assertions depend on stable errno mapping.

Study notes: preservation is modeled as session-scoped ownership plus global deduplication (`EBUSY` on second preserve), and sessions appear to remain valid after closing the main device FD.
