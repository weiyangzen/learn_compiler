# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_exception_with_invalid_guest_state.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_exception_with_invalid_guest_state.c`
Purpose: verifies KVM survives attempts to run with invalid guest state while exceptions are pending and reports emulation failure rather than crashing. Important symbols: `guest_ud_handler()` looping on `ud2`, `set_or_clear_invalid_guest_state()` making TR unusable, timer-based `sigalrm_handler()`, and `run_vcpu_with_invalid_state()` which runs twice on purpose. Dependencies/integration: Intel-only, requires unrestricted guest disabled, uses host signal/timer interruption plus `vcpu_events_get()` to detect a pending exception window. Risks/study notes: this is a race-oriented robustness test; it targets the gap between KVM queueing an exception and re-entering the guest.
