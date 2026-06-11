# Research: sources/bpf-next/arch/arm64/kvm/stacktrace.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/stacktrace.c`
Purpose: dump nVHE hypervisor backtraces, with separate mechanisms for non-protected nVHE and protected KVM.

Important symbols/configuration:
- Stack discovery: `stackinfo_get_hyp*()` and `stackinfo_get_overflow*()`.
- Address translation: `kvm_nvhe_stack_kern_va()` / `kvm_nvhe_stack_kern_record_va()`.
- Unwinding: `unwind_next()`, `unwind()`.
- Output paths: `hyp_dump_backtrace()` for direct host unwinding, `pkvm_dump_backtrace()` for shared-buffer replay, `kvm_nvhe_dump_backtrace()` dispatcher.
- Optional protected-mode support depends on `CONFIG_PKVM_STACKTRACE`.

Dependencies/integration:
- Uses nVHE per-CPU symbols, unwind helpers, KVM logging, and a shared per-CPU buffer in protected mode.

Risks:
- Correctness depends on translating hypervisor-private stack addresses into kernel VAs before unwinding.
- Protected mode cannot dump useful traces without `CONFIG_PKVM_STACKTRACE`.
- Unwinding stops on invalid frame conversion with no recovery path.

Study notes:
- The critical design point is mode split: EL1 unwinds HYP stacks only when the host can directly map them; otherwise EL2 pre-dumps PCs into a shared buffer.
