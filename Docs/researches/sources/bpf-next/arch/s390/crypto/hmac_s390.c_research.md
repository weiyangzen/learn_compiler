# Research: sources/bpf-next/arch/s390/crypto/hmac_s390.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/crypto/hmac_s390.c`
- Purpose: synchronous HMAC-SHA224/256/384/512 implementation using s390 KMAC/KIMD/KLMD instructions.
- Important symbols: `s390_hmac_ctx` holds key block; `s390_kmac_sha2_ctx` tracks parameter block, GR0 control bits, and processed length; `s390_hmac_sha2_setkey/init/update/finup/digest/export/import` implement shash API; macro `S390_HMAC_SHA2_ALG` instantiates four algorithms.
- Dependencies/integration: depends on CPACF SHA/KMAC availability, Linux shash API, SHA2 constants, and export/import state formats sized to standard SHA state structures.
- Risks/study notes: update only processes whole blocks and returns remainder length to the generic shash buffering model. Export/import state layout is custom and derived from blocksize/digestsize, so compatibility matters if touched.
