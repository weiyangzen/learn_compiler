# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/exit_on_emulation_failure_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/exit_on_emulation_failure_test.c`
Minimal harness for `KVM_CAP_EXIT_ON_EMULATION_FAILURE`: guest executes unsupported `flds` against MMIO to force emulation, host expects `KVM_EXIT_INTERNAL_ERROR`, validates failure payload via `handle_flds_emulation_failure_exit()`, skips the opcode, and confirms guest completion. Integration is mostly through `flds_emulation.h` plus a single MMIO mapping. Main study value is the expected structure of `run->emulation_failure`; risk is narrow opcode coverage by design.
