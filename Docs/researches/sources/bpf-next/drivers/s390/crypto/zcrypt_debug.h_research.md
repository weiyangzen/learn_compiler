# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_debug.h

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_debug.h`
Purpose: debug wrapper header around s390 debug facilities for zcrypt. Important symbols/configuration: DBF levels `DBF_ERR/WARN/INFO/DEBUG`, convenience mappings `RC2ERR/RC2WARN`, logging macros `ZCRYPT_DBF*`, global `zcrypt_dbf_info`, and debug init/exit prototypes. Dependencies/integration: every zcrypt source here uses these macros for trace/error reporting; backed by `asm/debug.h`. Risks/study notes: logging is centralized but format safety depends on callers; `ZCRYPT_DBF_MAX_SPRINTF_ARGS` hints at backend constraints.
