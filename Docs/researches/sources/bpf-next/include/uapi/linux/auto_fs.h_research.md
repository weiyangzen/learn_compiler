# Research: sources/bpf-next/include/uapi/linux/auto_fs.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/auto_fs.h`
- Purpose: core autofs protocol definitions: daemon packet formats, ioctl numbers, mount types, and protocol version constants.
- Important symbols/configuration: protocol versions/subversion, stable-width `autofs_wqt_t`, packet structs (`autofs_packet_missing`, `expire`, `autofs_v5_packet`, unions), ioctl set (`AUTOFS_IOC_*`), expire flags, mount-type helpers (`AUTOFS_TYPE_*`, inline setters/testers), notification enum.
- Dependencies/integration: shared between kernel autofs and userspace automount daemon; `auto_fs4.h` is just a compatibility include.
- Risks: protocol versioning matters because packet formats changed between v3/v4/v5; width of `autofs_wqt_t` is explicitly frozen across compat modes; path buffers are fixed `NAME_MAX+1`.
- Study notes: the file documents both ioctl ABI and daemon pipe packet ABI. The versioned packet families are the main study target.
