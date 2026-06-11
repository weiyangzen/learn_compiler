# Research: sources/bpf-next/include/linux/signal_types.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/signal_types.h`
- Purpose: foundational signal-related type definitions shared across kernel signal handling.
- Important symbols: `kernel_siginfo_t`, `struct sigqueue`, `sigpending`, `sigaction`, `k_sigaction`, `ksignal`, `old_sigaction`, and flag definitions `SA_IMMUTABLE`, `UAPI_SA_FLAGS`.
- Dependencies/configuration: imports UAPI signal layout via `__SIGINFO`; conditional fields depend on arch flags like `__ARCH_HAS_IRIX_SIGACTION`, `__ARCH_HAS_SA_RESTORER`, `__ARCH_HAS_KA_RESTORER`, and `CONFIG_OLD_SIGACTION`.
- Integration role: provides the concrete layouts used by signal queues, per-handler action tables, and kernel-internal delivery records.
- Risks: this is ABI-adjacent data layout; arch-specific field ordering and UAPI flag composition must remain consistent with userspace expectations.
- Study notes: `SA_IMMUTABLE` is kernel-internal and exists specifically to avoid races between sigaction changes and forced signals.
