# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/stacktrace.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/stacktrace.c`
- Purpose: captures enough stack state for host-side backtraces after hyp panic, with different handling for non-protected nVHE and protected pKVM.
- Important symbols/config: per-CPU `overflow_stack`, `kvm_stacktrace_info`, and optional `pkvm_stacktrace`; `hyp_prepare_backtrace()` stores FP/PC and stack bounds; `pkvm_save_backtrace()` unwinds into a shared buffer when `CONFIG_PKVM_STACKTRACE` is enabled; public entry is `kvm_nvhe_prepare_backtrace()`.
- Dependencies/integration: panic path in `switch.c` calls this; protected unwinding uses `asm/stacktrace/nvhe.h` helpers and per-CPU stack layout from init params.
- Risks/study notes: protected mode exposes a bounded PC list instead of raw stack pointers; unwind quality depends on valid frame records and shared stack buffer sizing.
