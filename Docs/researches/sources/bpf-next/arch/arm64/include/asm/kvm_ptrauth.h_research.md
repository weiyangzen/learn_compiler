# Research: sources/bpf-next/arch/arm64/include/asm/kvm_ptrauth.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_ptrauth.h`
- Purpose: guest/host pointer-authentication save/restore helpers for KVM, in both assembly and C forms.
- Key symbols/config: assembly macros `ptrauth_{save,restore}_state`, `ptrauth_switch_to_{guest,hyp}` operate on APIA/APIB/APDA/APDB/APGA key pairs and gate on `HCR_API|HCR_APK`; C-side `ptrauth_save_keys()` snapshots the same registers into `kvm_cpu_context`.
- Integration/risk/study: depends on `sysreg.h` and KVM context offsets; ordering and offset assumptions are critical because these keys are security state, not optional debug state.
