# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/page_fault_test.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/page_fault_test.c`
- Purpose: large matrix test for arm64 stage-2 fault handling across access types, punched holes, userfaultfd demand paging, dirty logging, read-only memslots, no-syndrome accesses, exec, `AT`, `dc zva`, and LSE CAS.
- Important symbols/config: `struct test_desc`, command bits (`CMD_*`), guest operations (`guest_read64`, `guest_write64`, `guest_at`, `guest_exec`, etc.), UFFD plumbing, MMIO handlers, dirty-log checks, and macro-generated test table entries.
- Dependencies/integration: uses KVM selftest VM/memslot helpers, guest modes, `userfaultfd_util.h`, custom abort handlers, direct guest PTE mapping via `TEST_PTE_GVA`, and ELF loading into the VM.
- Integration role: each table entry defines guest preparation, host-side hole marking, optional UFFD/MMIO/failure handlers, and expected event counts; `run_test()` instantiates a fresh VM per mode and test.
- Risks: extremely stateful and combinatorial; correctness depends on subtle differences between syndrome/no-syndrome exits, PT-walk writes, AF behavior, and backing-source semantics.
- Study notes: the macro-generated `tests[]` is the real spec; understanding `handle_cmd()` and `vcpu_run_loop()` makes the host/guest handshake clear.
