# Research: sources/bpf-next/include/uapi/linux/rio_cm_cdev.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/rio_cm_cdev.h`
- Purpose/integration: char-device ioctl ABI for RapidIO channelized messaging.
- Key symbols/deps: depends on `linux/types.h`; defines channel/message/accept structs and `RIO_CM_*` ioctls for endpoint listing, channel creation/bind/listen/accept/connect/send/receive, and mport listing.
- Risks/study notes: timeout semantics are encoded in comments (`0 = blocking`); ABI is simple ioctl-plus-struct, with no explicit packing annotations, so native alignment is part of the contract.
