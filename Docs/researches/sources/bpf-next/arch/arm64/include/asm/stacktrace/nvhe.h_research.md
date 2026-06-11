# Research: sources/bpf-next/arch/arm64/include/asm/stacktrace/nvhe.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/stacktrace/nvhe.h`
Purpose: KVM nVHE hypervisor unwind support. It provides `kvm_nvhe_unwind_init()` and, for non-protected nVHE builds, declares per-CPU HYP overflow/stacktrace state and `kvm_nvhe_dump_backtrace()`. Risk: host-side unwinding is only possible when HYP memory is host-accessible; protected mode must dump via shared buffers elsewhere.
