# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/amx_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/amx_test.c`
- Purpose: validates AMX XTILE state handling in KVM: load/configure, save/restore across userspace exits and full VM recreation, `KVM_SET_XSAVE` restoration, and XFD-triggered `#NM`.
- Key pieces: raw AMX helpers (`__ldtilecfg`, `__tileloadd`, `__tilerelease`, `__xsavec`) and `check_xtile_info()` assert expected XTILE properties; guest sync flags (`TEST_SAVE_TILEDATA`, `TEST_COMPARE_TILEDATA`, `TEST_RESTORE_TILEDATA`, `TEST_SAVE_RESTORE`) drive host actions; the host snapshots full vCPU state with `vcpu_save_state()`, compares tile XSAVE payloads, restores XSAVE, and recreates the VM to verify persistence.
- Dependencies / risks / notes: requires AMX/XFD/XSAVE features plus permission enablement via `vm_xsave_require_permission(XFEATURE_MASK_XTILE_DATA)`; some checks hardcode exact XTILE offsets/sizes, so they are intentionally strict about current ABI expectations; this is both a guest-state test and a save/restore ABI test for KVM’s xstate handling.
