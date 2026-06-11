# Research: sources/bpf-next/tools/testing/selftests/bpf/bpf_experimental.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_experimental.h`
- Purpose: large umbrella header exposing experimental BPF helpers, ksyms, assertion macros, address-space-cast support, preemption guards, iterator APIs, and interrupt-context helpers.
- Important symbols: convenience allocators `bpf_obj_new` / `bpf_percpu_obj_new`, exception machinery (`bpf_throw`, `__exception_cb`, `bpf_assert*`), compare/assert inline-asm macros, `bpf_guard_preempt()`, iterator ksym declarations, `bpf_addr_space_cast`, and context helpers such as `bpf_in_interrupt()`.
- Dependencies/integration: pulls in `vmlinux.h`, libbpf tracing/helper headers, `bpf_may_goto.h`, arch-specific kernel symbols, and many weak/experimental ksyms that may or may not exist at runtime.
- Risks/study notes: this file is ABI-sensitive and verifier-sensitive. Many paths are architecture-conditional and kernel-version-conditional. The inline asm helpers are powerful but brittle if the underlying instruction encoding or verifier expectations change.
