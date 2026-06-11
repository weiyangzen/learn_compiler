# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_preemption_timer_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_preemption_timer_test.c`
Purpose: checks that nested-state save/restore does not incorrectly restart the VMX preemption timer from its full initial value. Important symbols: `PREEMPTION_TIMER_VALUE`, threshold constant, shared timestamps `l{1,2}_vmx_pt_*`, `l2_guest_code()` timing loop and sync, and `l1_guest_code()` enabling timer controls and comparing expiry against TSC-derived deadlines. Dependencies/integration: requires VMX and nested state, reads VMX capability MSRs directly, and saves/restores the entire vCPU between UCALL stages. Risks/study notes: result interpretation is asymmetric by design: L1 expiry must not be early, L2 observed expiry must not be late, reflecting decayed timer preservation across migration.
