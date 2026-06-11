# Research: sources/bpf-next/arch/s390/include/asm/cpacf.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cpacf.h`
Purpose/role: major inline interface to s390 CP Assist for Cryptographic Functions. It defines opcode/function-code constants, facility checking/query helpers, and execution wrappers for `KM`, `KMC`, `KIMD`, `KLMD`, `KMAC`, `KMCTR`, `PRNO`, `PCC`, `PCKMO`, `KMA`, and related query paths.

Dependencies/integration: depends on facility bits, condition-code helpers, register-pair calling conventions, and sanitizer unpoisoning for TRNG output. Risks/study notes: query wrappers validate opcode/facility presence, but execution wrappers generally assume callers already checked capability and parameter-block format; all these structs/codes are hardware ABI and easy to misuse if function-code and block layout drift.
