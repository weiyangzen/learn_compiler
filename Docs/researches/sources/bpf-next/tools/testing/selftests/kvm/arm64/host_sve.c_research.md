# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/host_sve.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/host_sve.c`
- Purpose: verifies host-side SVE predicate register state survives signal save/restore and repeated `KVM_RUN` transitions.
- Important symbols: `guest_code()` emits `UCALL_NONE` ten times, `handle_sigill()`, `register_sigill_handler()`, `do_sve_roundtrip()`, `test_run()`.
- Dependencies/integration: checks host `HWCAP_SVE` with `getauxval()`, uses inline SVE assembly plus a deliberate `udf #0` to force signal delivery, and runs a trivial guest VM only to stress host context switching through KVM.
- Integration role: this is primarily a host-kernel/KVM host-save-restore test, not a guest SVE feature test.
- Risks: relies on signal handler correctness and inline assembly clobber behavior; it intentionally does not validate guest SVE.
- Study notes: the key invariant is predicate bit count before/after the SIGILL roundtrip; repeated calls around `vcpu_run()` probe KVM host context preservation.
