# Research: sources/bpf-next/arch/arm64/kernel/process.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/process.c`
Purpose: large arm64 process/thread lifecycle and context-switch implementation. Important areas: reboot/halt paths, register dumping, thread flush/copy/release, TLS/GCS/POE/TPIDR2 preservation, SME/ZA inheritance, TSC mode, tagged-address control, and `__switch_to()`. Dependencies: broad CPU-feature plumbing, FPSIMD/SVE/SME/GCS/MTE/pointer-auth subsystems, scheduler structures, sysregs, and cpufeature alternatives. Integration: this is the central arm64 task-state coordinator tying architectural features into fork/exec/switch/ptrace-visible state. Risks/study notes: many paths are feature-gated and must preserve ordering with live sysregs; `update_sctlr_el1()` explicitly never clears `EnIA` in-kernel; clone behavior around ZA/TPIDR2/GCS is subtle and worth tracing together with signal/ptrace code.
