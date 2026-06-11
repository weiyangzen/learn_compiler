# Research: sources/bpf-next/arch/openrisc/include/uapi/asm/ptrace.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/uapi/asm/ptrace.h`
- Purpose: userspace register-set ABI for ptrace/signal/core dumps.
- Important symbols: `struct user_regs_struct` with `gpr[32], pc, sr`; `struct __or1k_fpu_state` with only `fpcsr`.
- Dependencies/integration: kernel `ptrace.c`, `sigcontext.h`, and ELF core code serialize to this layout.
- Risks/study notes: notably omits `orig_gpr11`; FPU ABI exports control/status only because FP regs share GPR file in this port.
