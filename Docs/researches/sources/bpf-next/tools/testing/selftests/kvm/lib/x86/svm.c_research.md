# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/svm.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/svm.c`
- Purpose: nested SVM support layer that allocates guest SVM control pages, initializes VMCB state, enables NPT, and enters/exits L2 guests with handwritten assembly.
- Important symbols/config: `vcpu_alloc_svm()`, `vm_enable_npt()`, `generic_svm_setup()`, globals `guest_regs` and `rflags`, asm save/restore macros, `run_guest()`, and `open_sev_dev_path_or_exit()`.
- Dependencies/integration/risk/study notes: integrates with x86 processor helpers, SEV device access, and nested memstress/tests. Risk centers on raw VMCB/asm manipulation: register save layout, intercept bitmap choices, host EFER/CR state capture, and global scratch state make it easy to break nested tests with small ABI changes. Study `generic_svm_setup()` and `run_guest()` together.
