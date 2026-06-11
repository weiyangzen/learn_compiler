# Research: sources/bpf-next/arch/arm64/kernel/hyp-stub.S

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/hyp-stub.S`
Purpose: minimal EL2 hypervisor stub for HVC services before/without full KVM hypervisor, including vector installation, VHE finalisation, and soft restart routing. Important symbols are `__hyp_stub_vectors`, EL2 sync dispatcher `elx_sync`, `__finalise_el2`, `enter_vhe`, and callable wrappers `__hyp_set_vectors`, `__hyp_reset_vectors`, `finalise_el2`. Dependencies include EL2 setup macros, HVC ABI constants, idmap execution for MMU transitions, and VHE-capable system register aliases. Integration role: it provides early/standalone EL2 control used by boot, hibernation, and kexec paths before full hypervisor ownership exists. Risks are strict assumptions about MMU-off state when entering VHE, feature override interactions (`hvhe`), and invalid-vector infinite loops by design. Study notes: separate “stub HVC services” from the “convert EL1 host into VHE EL2 host” path.
