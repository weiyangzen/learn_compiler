# Research: sources/bpf-next/include/linux/auto_dev-ioctl.h

Source group: `group-003743-280c4fcde8de`
Grouped report: `Docs/researches/groups/group-003743-280c4fcde8de_research.md`

## `sources/bpf-next/include/linux/auto_dev-ioctl.h`
- Purpose: thin kernel wrapper that re-exports the userspace-visible autofs device ioctl definitions.
- Important symbols/config: only includes `<uapi/linux/auto_dev-ioctl.h>` behind a normal include guard.
- Dependencies: entirely dependent on the UAPI header for actual constants/structures.
- Integration role: lets in-kernel code include the same ioctl definitions without reaching into UAPI paths directly.
- Risks/study notes: no local policy or translation layer exists here; any semantic detail must be taken from the UAPI file.
