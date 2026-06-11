# Research: sources/bpf-next/arch/sparc/include/uapi/asm/openpromio.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/openpromio.h`
Purpose: UAPI for `/dev/openprom` and OpenPROM tree/property access. Important symbols: `openpromio`, `opiocdesc`, SunOS-compatible `OPROM*` ioctls, and BSD-style `OPIOC*` ioctls. Integration/risk/study: property payloads are variable-length/flexible-array based, and exact ioctl values matter for firmware tooling compatibility.
