# Research: sources/bpf-next/arch/loongarch/kvm/Makefile

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/Makefile`
- Builds the LoongArch KVM module/object set.
- `obj-$(CONFIG_KVM) += kvm.o` defines the aggregate target; `obj-y += switch.o` always builds the assembly world-switch object for the directory.
- `kvm-y` lists main functional units: exit handling, interrupt/MMU/timer/TLB/vCPU/vm code, three interrupt-controller devices, and irqfd glue.
- `CFLAGS_exit.o += $(call cc-disable-warning, override-init)` suppresses a specific compiler warning for `exit.c`.
- Study note: build composition shows interrupt-controller emulation is a first-class part of the in-kernel KVM implementation.
