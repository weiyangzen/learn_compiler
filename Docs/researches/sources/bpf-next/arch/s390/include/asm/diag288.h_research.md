# Research: sources/bpf-next/arch/s390/include/asm/diag288.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/diag288.h`
Purpose/role: inline wrapper for DIAG `0x288`, used for watchdog-like timer control. It defines min/max intervals, function codes, action codes, and `__diag288()`.

Dependencies/integration: uses register-pair calling convention and exception-table fixup to turn a failing diagnose into `-EINVAL`. Study note: the API exposes conceal/init/change/cancel function bits directly, so callers must pre-validate policy and timeout ranges themselves.
