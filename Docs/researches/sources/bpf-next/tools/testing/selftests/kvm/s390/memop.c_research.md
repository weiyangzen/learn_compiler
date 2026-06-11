# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/memop.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/memop.c`
- Purpose: broad s390 `KVM_S390_MEM_OP` coverage for logical, absolute, and SIDA accesses; read/write/cmpxchg; storage-key protection; override bits; injected exceptions; and generic error handling.
- Key pieces: `mop_desc` plus `ksmo_from_desc()` model the ioctl, and the `MOP`/`ERR_MOP`/`CHECK_N_DO` macros generate most calls; guest programs set up copy loops, storage keys, compare-exchange races, and protection scenarios; many tests contrast VM-scoped absolute ops with vCPU-scoped logical ops.
- Dependencies / risks / notes: depends on `KVM_CAP_S390_MEM_OP` and extension bits, sync-reg support, storage-key instructions, and raw control-register manipulation; this file is macro-heavy and stateful (`mem1`, `mem2`, stage sync), so following the test flow is easier if you start from `main()` and the named test helpers rather than from the macros; concurrency/cmpxchg sections are deterministic enough for selftest use but still the most brittle logic here.
