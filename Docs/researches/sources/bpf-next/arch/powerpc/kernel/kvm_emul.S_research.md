# Research: sources/bpf-next/arch/powerpc/kernel/kvm_emul.S

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/kvm_emul.S`
Purpose: assembly template bodies used by `kvm.c` to emulate sensitive instructions through the KVM magic page without exiting to the hypervisor in common cases.

Important symbols/configuration: templates include `kvm_emulate_mtmsrd`, `kvm_emulate_mtmsr`, `kvm_emulate_wrtee`, `kvm_emulate_wrteei_0`, and `kvm_emulate_mtsrin`; each exports branch/register/original-instruction offset metadata and template length; `SCRATCH_SAVE` / `SCRATCH_RESTORE` use magic-page scratch slots and a “critical” marker to protect the sequence.

Dependencies/integration: consumed directly by `kvm.c`, which copies these bodies into `kvm_tmp`, patches register loads/original opcodes/return branches, and then rewrites kernel instructions to branch into them.

Risks: templates assume exact shared-page layout and scratch semantics; they rely on the host observing `KVM_MAGIC_INT` and guest-updated `MSR` shadow values correctly; any mismatch between exported offsets and `kvm.c` expectations would silently corrupt generated code.

Study notes: read one template with its paired C patcher, e.g. `kvm_emulate_mtmsr` with `kvm_patch_ins_mtmsr()`, to see how the offset constants are consumed.
