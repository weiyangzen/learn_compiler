# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_ipi.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_ipi.c`
Exercises Hyper-V synthetic cluster IPI hypercalls in slow and fast forms, including `SEND_IPI` and `SEND_IPI_EX`, sparse-set and `HV_GENERIC_SET_ALL`, and VP IDs spanning multiple banks (`2` and `65`). Two receiver vCPUs spin in guest and count delivered interrupts; the sender issues hypercalls and checks per-vCPU counters after each stage. Depends on Hyper-V hypercall ABI, x2APIC, guest exception handling for the IPI vector, and host pthreads running receiver vCPUs concurrently. Risks are concurrency/timing sensitivity, mitigated only by NOP delays.
