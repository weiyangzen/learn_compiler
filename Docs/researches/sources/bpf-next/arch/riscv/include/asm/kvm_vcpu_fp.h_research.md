# Research: sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_fp.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_fp.h`
Declares guest/host floating-point state save/restore/reset APIs and per-register ioctl accessors, with no-op stubs when `CONFIG_FPU` is disabled. Integration is with `kvm_cpu_context` and ISA bitmaps; risk comes from matching real F/D support to save/restore paths.
