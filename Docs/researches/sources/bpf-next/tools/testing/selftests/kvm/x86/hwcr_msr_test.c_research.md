# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/hwcr_msr_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/hwcr_msr_test.c`
Exhaustively probes `MSR_K7_HWCR` bit legality by attempting each bit individually, expecting only documented valid bits (`18`, `24`) to stick, some bits to be ignored, and others to fail. `test_hwcr_bit()` checks `_vcpu_set_msr()` return count, readback masking, and reset-to-zero cleanup. Depends on AMD HWCR semantics but uses generic MSR helpers. Study note: it is a compact ABI matrix test for “legal vs ignored vs rejected” write classes.
