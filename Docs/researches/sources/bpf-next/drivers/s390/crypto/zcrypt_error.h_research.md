# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_error.h

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_error.h`
Purpose: shared error-response decoding for AP replies, especially type 82/88 and type 86 transport failures. Important symbols/configuration: `struct error_hdr`, reply/error code constants, and `convert_error()`. Dependencies/integration: used by both message type 50 and 6 paths; depends on `zcrypt_debug.h`, `zcrypt_api.h`, and `zcrypt_msgtype6.h` for queue IDs and type86 extended status. Risks/study notes: unknown reply codes default to retryable `-EAGAIN`, which is availability-friendly but may hide persistent protocol mismatches; type86 transport failures additionally log APFS.
