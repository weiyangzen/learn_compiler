# Research: sources/bpf-next/arch/x86/kvm/irq.h

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/irq.h`
- Purpose: common x86 KVM IRQ declarations for PIC/full-irqchip builds plus generic irqchip mode helpers.
- Important symbols/configuration: `struct kvm_kpic_state` and `struct kvm_pic` define the legacy PIC state model; `irqchip_full()`, `irqchip_split()`, and `irqchip_in_kernel()` expose memory-ordered reads of `kvm->arch.irqchip_mode`; `SELECT_PIC()` maps GSIs to master/slave PIC.
- Dependencies: includes core KVM and LAPIC headers, and conditionally exposes PIC APIs when `CONFIG_KVM_IOAPIC` is enabled.
- Integration role: shared type/prototype header consumed by PIC, PIT, IOAPIC, generic IRQ code, and other x86 KVM subsystems that need irqchip mode checks or timer migration hooks.
- Risks: the mode helpers rely on the paired `smp_wmb()` when setting `irqchip_mode`; callers must use these helpers instead of reading the field directly if they need ordering guarantees.
- Study notes: this header is mostly glue, but the PIC structs and irqchip mode helpers explain how much x86 KVM behavior is gated on “full”, “split”, or “none” irqchip configuration.
