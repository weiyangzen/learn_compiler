# Research: sources/bpf-next/include/uapi/linux/liveupdate.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/liveupdate.h`
- Purpose: ioctl ABI for `/dev/liveupdate`, exposing session-oriented preservation/restoration of kernel-backed resources across live kernel update.
- Important symbols: ioctl type `LIVEUPDATE_IOCTL_TYPE`, session-name sizing, session/device command enums, structs for `create_session`, `retrieve_session`, `preserve_fd`, `retrieve_fd`, `finish`, and matching ioctl macros.
- Dependencies/configuration: uses a uniform extensible-struct convention: first field is `size`, unknown tail bytes must be zero, and errno meanings are standardized in the header comments.
- Integration role: a userspace orchestrator creates/names sessions before update, asks the kernel to preserve selected FDs by opaque token, then reattaches/restores them after booting into the new kernel.
- Risks: very new ABI and highly stateful. Correct sequencing matters: preserve before update, retrieve session after update, retrieve preserved FDs before `FINISH`. The docs mention supported FD classes but actual support is kernel-dependent.
- Study notes: the top “General ioctl format” comment is essential: it defines forward-compat rules and expected errno interpretation for the entire ABI.
