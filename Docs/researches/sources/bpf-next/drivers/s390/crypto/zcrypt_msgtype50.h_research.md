# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_msgtype50.h

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_msgtype50.h`
Purpose: public header for message-type-50 registration and small helper constants. Important symbols/configuration: `MSGTYPE50_NAME`, default variant, `MSGTYPE50_CRB3_MAX_MSG_SIZE`, `MSGTYPE_ADJUSTMENT`, feature-class prototypes, and init/exit prototypes. Dependencies/integration: consumed by queue/card driver code and the `.c` implementation. Risks/study notes: `MSGTYPE_ADJUSTMENT` documents a subtle ABI quirk carried over from older message formats.
