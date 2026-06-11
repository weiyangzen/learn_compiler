# Research: sources/bpf-next/include/uapi/linux/remoteproc_cdev.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/remoteproc_cdev.h`
- Purpose/integration: minimal char-device ioctl ABI for remoteproc lifecycle behavior on device release.
- Key symbols/deps: depends on `linux/ioctl.h` and `linux/types.h`; defines magic `0xB7` and ioctls `RPROC_SET_SHUTDOWN_ON_RELEASE` / `RPROC_GET_SHUTDOWN_ON_RELEASE`.
- Risks/study notes: surface is intentionally tiny; the only exposed state is a boolean-like integer policy, so integration is straightforward.
