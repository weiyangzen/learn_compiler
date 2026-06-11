# Research: sources/bpf-next/arch/arm64/kvm/hyp/vhe/Makefile

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/Makefile`
- Purpose: build definition for the VHE EL2 KVM hyp objects.
- Important configuration: sets `asflags-y` and `ccflags-y` to `-D__KVM_VHE_HYPERVISOR__`, and suppresses `-Woverride-init` for `switch.o`.
- Object composition: local objects are `timer-sr.o sysreg-sr.o debug-sr.o switch.o tlb.o`; shared parent-directory objects include `vgic-v3-sr.o`, `aarch32.o`, `vgic-v2-cpuif-proxy.o`, `entry.o`, `fpsimd.o`, `hyp-entry.o`, `exception.o`, `vgic-v5-sr.o`.
- Integration role: defines the VHE hyp binary subset and shows that VGIC, exception, FPSIMD, timer, sysreg, and TLB code are all linked into the VHE EL2 image.
- Risks: relative object inclusion means shared code must remain compatible with VHE compile flags; `switch.o` explicitly needs relaxed diagnostics, suggesting initializer patterns that would otherwise warn.
- Study notes: useful as the quickest inventory of the VHE hyp runtime surface.
