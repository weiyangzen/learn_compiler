# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/fastops_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/fastops_test.c`
Stress-tests KVM forced-emulation “fastop” instruction handling by comparing native execution and `KVM_FEP` execution across unary, binary, shift, rotate, and divide instructions for `u8/u16/u32/u64`. The macro layer (`guest_test_fastop_*`) is the main implementation: it captures output values and flags, and for division also compares exception vectors. Depends on forced emulation support and selftest safe-asm macros. Risks are maintenance complexity from dense macro metaprogramming and subtle flag semantics, but that is also its value: it is broad emulator conformance coverage.
