# Research: sources/bpf-next/include/linux/auto_fs.h

Source group: `group-003743-280c4fcde8de`
Grouped report: `Docs/researches/groups/group-003743-280c4fcde8de_research.md`

## `sources/bpf-next/include/linux/auto_fs.h`
- Purpose: wrapper header for autofs core definitions, combining kernel FS/ioctl dependencies with exported UAPI autofs definitions.
- Important symbols/config: includes `<linux/fs.h>`, `<linux/ioctl.h>`, and `<uapi/linux/auto_fs.h>`; defines no new APIs itself.
- Dependencies: depends on VFS and ioctl core headers because autofs kernel users likely need those types/macros alongside the UAPI constants.
- Integration role: convenience include point for internal autofs code or related subsystems.
- Risks/study notes: like `auto_dev-ioctl.h`, this file is structural rather than behavioral; actual ABI details are in the UAPI header.
