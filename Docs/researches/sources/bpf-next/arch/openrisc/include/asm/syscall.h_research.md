# Research: sources/bpf-next/arch/openrisc/include/asm/syscall.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/syscall.h`
- Purpose: OpenRISC syscall register ABI helpers for tracing/seccomp/audit/common syscall code.
- Important symbols: syscall number/result live in `orig_gpr11`/`gpr[11]`; args are `gpr[3..8]`; `syscall_set_return_value()` uses GNU `?:`.
- Dependencies/integration: depends on `pt_regs` layout and `memcpy`; used by generic syscall instrumentation.
- Risks/study notes: rollback semantics assume syscall nr is mirrored in `gpr11`; any register ABI change would ripple here and through `entry.S`.
