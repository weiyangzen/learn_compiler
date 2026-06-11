# Research: sources/bpf-next/tools/testing/selftests/kvm/include/kvm_util_types.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/kvm_util_types.h`
- Purpose: small shared type/utility header defining `gpa_t`, `gva_t`, `INVALID_GPA`, and a custom `kvm_static_assert()` to avoid glibc/include-order ambiguity around `static_assert`.
- Dependencies/integration: imported broadly by arch and utility headers to keep address types stable across selftests. Risk/study: the custom assert macro is deliberate infrastructure, not style noise.
