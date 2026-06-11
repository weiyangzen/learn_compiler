# Research: sources/bpf-next/include/scsi/viosrp.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/scsi/viosrp.h`
Adds IBM virtual-I/O SRP transport definitions on top of generic SRP by including `<scsi/srp.h>`. Main symbols are `union srp_iu`, CRQ header/format/status enums, `struct viosrp_crq`, MAD message structs (`viosrp_empty_iu`, `viosrp_capabilities`), and the top-level `union viosrp_iu`.

Its role is a compatibility-preserving transport ABI between partitions on IBM systems, combining standard SRP IUs with CRQ/MAD framing. Risks are strict binary compatibility, fixed IU sizes (`SRP_MAX_IU_LEN`), and mixed message families in unions. Study note: this header is protocol-architecture surface, not helper logic; nearly every field is part of cross-OS interoperability.
