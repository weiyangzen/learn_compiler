# Research: sources/bpf-next/tools/testing/selftests/x86/lam.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/lam.c`
- Purpose: broad userspace ABI test for Linear Address Masking, covering pointer dereference, `mmap`, syscalls, `get_user()`, io_uring, inheritance across fork/thread/execve, and PASID/SVA ordering with DSA.
- Important symbols/config: arch_prctl constants `ARCH_*TAG*`; LAM mode `LAM_U57_BITS`; test dispatch via `struct testcases` and bitmask CLI `-t`; `set_lam()`, `get_lam()`, `set_metadata()`, `run_test()`.
- Dependencies: x86_64 LAM-capable CPU/kernel, `arch_prctl`, signals, io_uring syscalls, optional DSA/idxd sysfs, `memfd_create`, `clone`, `mmap`.
- Integration role: central x86 tagged-address regression suite, validating both generic pointer untagging and subsystem-specific adoption.
- Risks: uses raw sysfs `system("echo ...")` for DSA setup; child-thread LAM expectations are encoded in return codes and may be subtle; some skips are represented by magic return `3`; io_uring implementation is minimal and assumes kernel mappings/features.
- Study notes: there are two layers here: generic LAM behavior and PASID/SVA ordering constraints, with the latter effectively acting as an integration test against IOMMU/idxd plumbing.
