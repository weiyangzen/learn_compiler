# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/xapic_ipi_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/xapic_ipi_test.c`
Purpose: stress test for xAPIC IPI delivery to a halted vCPU while host memory migration moves the APIC access page backing around NUMA nodes. Important symbols: `test_data_page`, `halter_guest_code()`, `sender_guest_code()`, `guest_ipi_handler()`, host `vcpu_thread()`, and optional `do_migrations()` loop using `migrate_pages()`. Dependencies/integration: uses xAPIC MMIO path, two concurrently running vCPU threads, optional NUMA APIs, and vCPU stats such as `halt_exits`. Risks/study notes: it is designed to catch hangs and lost wakeups; diagnostic fields like TPR/PPR/LVR and migration counters are captured specifically for post-failure triage.
