# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nested_emulation_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nested_emulation_test.c`
Checks that forced emulation in nested guests still reports correct exit reasons and instruction lengths for intercepted instructions (`pause`, `hlt`) under both SVM and VMX. The test builds `l2_guest_code` dynamically, prefixing with a `kvm_fep` marker and padding unused bytes with `int3` so missed intercepts fail consistently, then launches/resumes L2 and compares exit reason and emulated instruction length to expected tables. Depends on forced emulation support and nested intercept controls. Study note: the dynamic code stream construction is the key mechanism.
