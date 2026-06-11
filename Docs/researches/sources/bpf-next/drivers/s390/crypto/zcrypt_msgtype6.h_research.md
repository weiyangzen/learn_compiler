# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_msgtype6.h

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_msgtype6.h`
Purpose: public protocol definitions and helpers for message type 6 / response type 86 handling. Important symbols/configuration: packed `type6_hdr`, `type86_hdr`, `type86_fmt2_ext`, variant constants, `LOW/MEDIUM/HIGH` cost markers, prep helper prototypes, and speed-index prototypes. Dependencies/integration: included across zcrypt queueing and error paths; the struct layouts are the ABI contract used by `zcrypt_msgtype6.c`. Risks/study notes: these packed headers are central to copy-in/copy-out math, so any field misinterpretation has direct transport impact.
