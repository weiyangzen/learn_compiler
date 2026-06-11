# Research: sources/bpf-next/arch/arm64/include/asm/kvm_emulate.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_emulate.h`
- Purpose: inline helpers and declarations for KVM exception injection, syndrome decoding, guest register access, nested-virt context tests, endianness conversion, and HCR/HCRX setup.
- Key symbols/config: `enum exception_type`, `vcpu_reset_hcr()`, `vcpu_{get,set}_reg()`, `is_hyp_ctxt()`, `vserror_state_is_nested()`, syndrome helpers like `kvm_vcpu_dabt_get_rd()`, `kvm_is_write_fault()`, `vcpu_data_{guest_to_host,host_to_guest}()`, `kvm_incr_pc()`, `kvm_pend_exception()`, and `vcpu_set_hcrx()`.
- Integration/risk/study: depends on `kvm_host.h`, `kvm_arm.h`, `kvm_hyp.h`, `kvm_nested.h`, `esr.h`, `virt.h`; this header encodes much of KVM’s fast-path interpretation logic, so bugs here become architectural behavior bugs rather than local implementation bugs.
