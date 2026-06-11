# Research: sources/bpf-next/arch/arm64/include/uapi/asm/kvm.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/kvm.h`
Purpose: primary arm64 KVM userspace ABI header.

Important symbols/configuration: register structs (`kvm_regs`, debug, PMU, event, MTE tag copy, counter offset), device/VGIC constants, vCPU feature bits, PSCI constants, hypercall exit flags, and the large register-ID encoding scheme for core regs, sysregs, timers, SVE, firmware pseudo-registers, and feature bitmaps.

Dependencies/integration: builds on ptrace/SVE context UAPI and generic KVM ioctl conventions. It defines the userspace-visible contract for VMMs like QEMU.

Risks/study notes: this is dense ABI territory. Notable footgun documented inline: `KVM_REG_ARM_TIMER_CVAL` and `..._CNT` are historically swapped and must remain that way. Offsets/encodings are source-level ABI, not just implementation detail.
