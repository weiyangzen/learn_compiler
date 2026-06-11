# Research: sources/bpf-next/include/uapi/linux/param.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/param.h`
Purpose: thin UAPI forwarding header for architecture-specific parameter constants. Its only real integration role is including `<asm/param.h>`. Risks/study: all semantics live in the arch header, so this file is just the stable include path.
