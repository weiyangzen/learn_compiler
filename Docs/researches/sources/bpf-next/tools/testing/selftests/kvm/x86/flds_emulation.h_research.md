# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/flds_emulation.h

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/flds_emulation.h`
Small helper header encapsulating the unsupported `flds [eax]` opcode and validation of KVM’s emulation-failure exit payload. `flds()` injects raw bytes; `handle_flds_emulation_failure_exit()` asserts `KVM_EXIT_INTERNAL_ERROR`, `KVM_INTERNAL_ERROR_EMULATION`, presence of instruction bytes, exact opcode bytes, then advances RIP by 2. It integrates directly with tests that want deterministic emulator failure handling. Risk is intentional brittleness to opcode shape; any KVM payload ABI change will break consumers quickly.
