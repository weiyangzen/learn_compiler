# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/tsc_msrs_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/tsc_msrs_test.c`
Purpose: verifies interplay between guest/host writes to `MSR_IA32_TSC` and `MSR_IA32_TSC_ADJUST`, especially preservation of host-side offset vs guest-visible adjust semantics. Important symbols: rounding macros based on `UNITY`, `HOST_ADJUST`, `GUEST_STEP`, staged `guest_code()`, and `run_vcpu()` printing per-stage kselftest results. Dependencies/integration: uses direct guest MSR access and host-side `vcpu_{get,set}_msr()` on a single vCPU. Risks/study notes: values are rounded to avoid false failures from TSC motion; the file is effectively a truth table for host/guest update semantics across the two MSRs.
