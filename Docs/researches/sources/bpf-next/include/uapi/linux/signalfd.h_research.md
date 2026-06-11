# Research: sources/bpf-next/include/uapi/linux/signalfd.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/signalfd.h`
- Purpose: signalfd userspace ABI for file-descriptor-based signal delivery.
- Important symbols/config: flags `SFD_CLOEXEC`, `SFD_NONBLOCK`, and fixed-size `struct signalfd_siginfo`.
- Dependencies/integration: maps signal delivery into `read(2)` records; uses `fcntl` flag values directly.
- Risks: struct size is intentionally frozen/padded to 128 bytes; consumers must not assume exact overlap with `siginfo_t`. Comment typo says “strcture”.
- Study notes: this is a read ABI, so fixed-width field choices are deliberate for compat stability.
