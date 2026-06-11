# Research: sources/bpf-next/arch/x86/include/asm/virt.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/virt.h`
Purpose: x86 virtualization lifecycle/emergency hooks, mainly for KVM-aware reboot/disable flows. Important symbols: callback typedef `cpu_emergency_virt_cb`, `virt_rebooting`, `x86_virt_init()`, reference counting APIs `x86_virt_get_ref()`/`put_ref()`, emergency disable helper, and callback registration functions. Dependencies: `asm/reboot.h` and `CONFIG_KVM_X86`. Integration role: provides a narrow arch interface for virtualization-aware subsystems to coordinate teardown and emergency CPU-side virtualization disable. Risks: when KVM support is off, most functionality collapses to stubs or `-ENOENT`; callers must tolerate that configuration split.
