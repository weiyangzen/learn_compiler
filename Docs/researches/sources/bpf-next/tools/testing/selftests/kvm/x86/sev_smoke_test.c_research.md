# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/sev_smoke_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/sev_smoke_test.c`
Purpose: smoke tests SEV/SEV-ES/SNP guests for basic register/MSR access, GHCB termination flow, shutdown handling, and XSAVE/VMSA synchronization. Important symbols: guest variants `guest_sev_code`, `guest_sev_es_code`, `guest_snp_code`, assembly entry `guest_code_xsave`, `test_sync_vmsa()`, `test_sev()`, and `test_sev_shutdown()`. Dependencies/integration: uses SEV VM creation/launch helpers, GHCB MSR termination protocol, and XSAVE state ioctls. Risks/study notes: SEV-ES/SNP completion is signaled via `KVM_EXIT_SYSTEM_EVENT` instead of ucalls; `compare_xsave()` is a raw byte comparison, so it is sensitive to exact XSAVE image preservation.
