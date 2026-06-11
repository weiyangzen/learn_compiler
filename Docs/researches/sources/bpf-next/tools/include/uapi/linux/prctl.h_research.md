# Research: sources/bpf-next/tools/include/uapi/linux/prctl.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/prctl.h`
- Purpose: numeric command/flag definitions for `prctl(2)` plus related ABI structs.
- Important symbols: broad `PR_SET_*`/`PR_GET_*` command space, `struct prctl_mm_map`, security and architecture controls (`NO_NEW_PRIVS`, speculation, PAC, MTE, SVE/SME, RISC-V vector/icache, PPC DEXCR, shadow stack, futex hash).
- Dependencies: `<linux/types.h>`.
- Integration role: shared syscall ABI used by libc wrappers and low-level tools that configure process behavior, security, architecture extensions, or checkpoint/restore state.
- Risks: command numbers are append-only and architecture-conditional semantics vary; some constants are intentionally reserved or obsolete but must not be reused; flags frequently combine bitmasks with sub-ops.
- Study notes: this header is definition-only; actual availability depends on kernel config and architecture, so code must handle `EINVAL`/`ENOTSUPP` at runtime.
