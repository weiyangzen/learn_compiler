# Research: sources/bpf-next/include/uapi/linux/pidfd.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/pidfd.h`
- Purpose/integration: UAPI contract for pidfd operations: open flags, signal-routing flags, namespace/info ioctls, and the extensible `struct pidfd_info` returned by `PIDFD_GET_INFO`.
- Key symbols/deps: pulls in `linux/types.h`, `linux/fcntl.h`, `linux/ioctl.h`; aliases `PIDFD_NONBLOCK`/`PIDFD_THREAD` to existing open flags; defines namespace getter ioctls plus `_IOWR(..., struct pidfd_info)`; `PIDFD_INFO_SIZE_VER*` and `supported_mask` are explicit ABI versioning hooks.
- Risks/study notes: userspace must treat `pidfd_info.mask` like `statx` and verify returned bits before reading fields; comments warn data can be stale immediately after ioctl success; `PIDFD_STALE`/`PIDFD_AUTOKILL` exist only under `__KERNEL__`, so they are not userspace ABI.
