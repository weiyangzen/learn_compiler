# Research: sources/bpf-next/include/uapi/linux/if_phonet.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_phonet.h`
- Purpose: Phonet MTU constants.
- Important symbols: `PHONET_MIN_MTU`, `PHONET_MAX_MTU`, `PHONET_DEV_MTU`.
- Dependencies/integration: standalone UAPI for Phonet-capable device/protocol code.
- Risks: unusual large max MTU (`65541`) reflects protocol length semantics, not typical netdev MTUs.
- Study notes: purely constants, no structs or ioctls.
