# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/svm_lbr_nested_state.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/svm_lbr_nested_state.c`
Purpose: tests nested SVM save/restore behavior for last-branch recording, both with and without virtual LBR (`LBRV`) enabled. Important symbols: `lbr_branch`, `RECORD_AND_CHECK_BRANCH`, `CHECK_BRANCH_MSRS`, `CHECK_BRANCH_VMCB`, and `vmcb->control.misc_ctl2 = SVM_MISC2_ENABLE_V_LBR`. Dependencies/integration: SVM selftest helpers, branch MSRs, and `vcpu_save_state()` / `vcpu_load_state()` on every sync. Risks/study notes: expected behavior intentionally changes with `nested_lbrv`; with virtualization enabled, L1 and L2 LBR state should separate between MSRs and VMCB, otherwise L2 should overwrite shared MSRs.
