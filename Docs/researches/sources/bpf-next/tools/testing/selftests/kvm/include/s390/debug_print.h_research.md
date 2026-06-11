# Research: sources/bpf-next/tools/testing/selftests/kvm/include/s390/debug_print.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/debug_print.h`
- Purpose: debug-only printing helpers for raw memory, PSW state, `kvm_run`, SIE block, and synchronized register blocks on s390.
- Dependencies/integration: uses `pr_debug`, `exit_reason_str()`, `struct kvm_s390_sie_block`, and `struct kvm_run`; meant for failure triage in s390 selftests. Risk/study: raw casts/dumps assume ABI layouts and readable mappings; these helpers are diagnostic, not type-safe.
