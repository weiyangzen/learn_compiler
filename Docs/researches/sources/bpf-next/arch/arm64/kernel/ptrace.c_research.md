# Research: sources/bpf-next/arch/arm64/kernel/ptrace.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/ptrace.c`
Purpose: arm64 ptrace/regset implementation for native and compat tasks, including GPR/FPSIMD/TLS/system-call regsets, hw breakpoints/watchpoints, SVE/SME/ZA/ZT, PAC, tagged-address control, POE, GCS, syscall-stop reporting, and user-register validation. Key symbols: `aarch64_regsets[]`, `user_aarch64_view`, compat views, numerous `*_get`/`*_set` handlers, `compat_arch_ptrace()`, `task_user_regset_view()`, `syscall_trace_enter/exit()`, and `valid_user_regs()`. Dependencies: ptrace core, perf hw breakpoints, FPSIMD/SVE/SME/GCS/MTE/PAC subsystems, regset helpers, and thread flags. Integration: this is the user-visible architectural state ABI for debugging, core dumps, CRIU-like restore, and syscall tracing. Risks/study notes: feature-specific regsets must preserve live-vs-saved state coherency; syscall-stop ABI intentionally clobbers x7/r12 temporarily to encode entry/exit direction, which is easy to miss when studying tracer-visible behavior.
