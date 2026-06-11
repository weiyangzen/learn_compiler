# Research: sources/bpf-next/include/uapi/linux/patchkey.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/patchkey.h`
Purpose: compatibility header defining `_PATCHKEY(id)` for OSS/soundcard consumers. It enforces indirect inclusion via `_LINUX_PATCHKEY_H_INDIRECT`, uses `<endian.h>` in userspace, and generates endian-specific tag values. Risks/study: direct inclusion is a hard error, and the macro’s value is byte-order dependent, so any binary protocol using it must not assume host-independent literal encoding.
