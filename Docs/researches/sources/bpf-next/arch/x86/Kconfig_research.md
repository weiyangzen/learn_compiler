# Research: sources/bpf-next/arch/x86/Kconfig

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/Kconfig`
- Purpose: top-level x86 architecture configuration for both 32-bit and 64-bit kernels; defines architecture identity (`X86`, `X86_32`, `X86_64`), selects common infrastructure, and exposes major platform, boot, memory, mitigation, virtualization, and compatibility options.
- Important symbols/configuration: `64BIT`, `X86_32`, `X86_64`, `X86`; large select matrix for arch capabilities (`HAVE_EBPF_JIT`, `ARCH_WANT_DEFAULT_BPF_JIT`, tracing, objtool, KASLR, KEXEC, EFI, CPU mitigations); CPU and platform toggles such as `SMP`, `X86_X2APIC`, `X86_FRED`, `AMD_MEM_ENCRYPT`, `NUMA`, `IA32_EMULATION`, `X86_X32_ABI`.
- Dependencies/integration: fans out into `arch/x86/xen/Kconfig`, `arch/x86/Kconfig.cpu`, `arch/x86/events/Kconfig`, `kernel/Kconfig.hz`, `drivers/*/Kconfig`, `arch/x86/kvm/Kconfig`, `arch/x86/Kconfig.cpufeatures`, and `arch/x86/Kconfig.assembler`; many build-time feature tests use compiler/binutils probes (`cc-option`, assembler tests, objcopy checks).
- Integration role: this file is the policy layer that decides which x86 boot code, memory layout, unwinders, mitigations, EFI paths, hypervisor code, and binary ABI compatibility code become part of the build.
- Risks: heavy use of `select` can silently force subsystems on; many options alter ABI/boot expectations (`VMSPLIT_*`, `MODIFY_LDT_SYSCALL`, `X86_VSYSCALL_EMULATION`, `EFI_MIXED`, `RELOCATABLE`, `RANDOMIZE_BASE`); security/perf tradeoffs are explicit in mitigation and TSX options; several options are legacy-only but still widen attack surface.
- Study notes: pay attention to config chains tied to boot/compressed code in this subset: `EFI`, `RANDOMIZE_BASE`, `RANDOMIZE_MEMORY`, `AMD_MEM_ENCRYPT`, `INTEL_TDX_GUEST`, `UNACCEPTED_MEMORY`, `X86_NEED_RELOCS`, `EARLY_PRINTK`, `UNWINDER_ORC`, `CPU_MITIGATIONS`.
