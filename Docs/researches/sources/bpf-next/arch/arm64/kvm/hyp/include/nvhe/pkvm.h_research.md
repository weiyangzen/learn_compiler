# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/pkvm.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/pkvm.h`
- Purpose: core pKVM hyp-side VM/vCPU object model and lifecycle API.
- Important symbols/config:
  `struct pkvm_hyp_vcpu`, `struct pkvm_hyp_vm`, helpers `pkvm_hyp_vcpu_to_hyp_vm()`, `pkvm_hyp_vcpu_is_protected()`, `pkvm_hyp_vm_is_protected()`;
  lifecycle/load APIs `__pkvm_reserve_vm()`, `__pkvm_init_vm()`, `__pkvm_init_vcpu()`, teardown helpers, VM lookup helpers, pVM trap handlers.
- Dependencies/integration:
  embeds normal `struct kvm` / `struct kvm_vcpu` inside hyp-owned wrappers, keeping backpointers to untrusted host objects.
- Risks:
  mixed trusted/untrusted object pointers are explicit design points; callers must respect which side owns truth.
- Study notes:
  useful for understanding how protected VMs reuse standard KVM structs while relocating authority into EL2.
