# Research: sources/bpf-next/arch/powerpc/kernel/kvm.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/kvm.c`
Purpose: paravirtualized guest-side live patching for KVM on PowerPC using the “magic page,” replacing selected privileged register accesses and control instructions with guest-friendly sequences.

Important symbols/configuration: `kvm_use_magic_page()` maps the shared page via `epapr_hypercall`, scans kernel text, and rewrites matched instructions through `kvm_check_ins()`; multiple `kvm_patch_ins_*()` helpers replace MFSPR/MTSPR, `mtmsr[d]`, `wrtee[i]`, `mtsrin`, `tlbsync`, etc.; scratch code is allocated from `kvm_tmp` and patched with branch offsets into `kvm_emul.S` templates. Enabled only if `kvm_para_available()`, `epapr_paravirt_enabled`, and `KVM_FEATURE_MAGIC_PAGE` are present.

Dependencies/integration: depends on KVM paravirt shared struct layout (`struct kvm_vcpu_arch_shared`), ePAPR hypercalls, text section bounds (`_stext/_etext`), cache flush, and template blobs exported by `kvm_emul.S`.

Risks: runtime text scanning/patching is architecture- and relocation-sensitive; some relocatable Book3S cases deliberately skip branch patching in interrupt handlers; `kvm_patching_worked` is best-effort, so partial optimization failure must still leave a functional kernel.

Study notes: this file is easier to read if split into patch emitters, template allocator/branch wiring, instruction classifier, then init path; the magic-page offsets are the ABI surface with the hypervisor.
