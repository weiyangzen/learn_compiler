## `sources/bpf-next/arch/x86/include/asm/x86_init.h`
Purpose: central x86 platform-init contract, exposing function-pointer tables for early boot, paging, IRQs, ACPI, hypervisor hooks, guest memory-encryption transitions, and runtime platform services. Important symbols: `x86_init`, `x86_cpuinit`, `x86_platform`, `x86_apic_ops`, plus structs like `x86_init_ops`, `x86_platform_ops`, `x86_guest`; config is indirect via whichever subarch/platform code fills these tables. Dependencies/integration: consumed across x86 boot/runtime code to decouple generic init from OEM, hypervisor, and confidential-guest implementations. Risks/study notes: this is ABI-like internal plumbing where missed callback setup or wrong noop/default behavior can break early boot, interrupt routing, or encryption-state changes; trace where tables are populated before reasoning about behavior.

## `sources/bpf-next/arch/x86/include/asm/xen/cpuid.h`
Purpose: defines Xen CPUID leaf layout and feature bits used to detect Xen and query paravirtual/HVM capabilities. Important symbols: `XEN_CPUID_FIRST_LEAF`, signature constants, `XEN_CPUID_TSC_*`, `XEN_HVM_CPUID_*`, `XEN_CPUID_MACHINE_ADDRESS_WIDTH_MASK`. Dependencies/integration: paired with CPUID probing in Xen guest code and KVM/Xen emulation paths that must honor the documented leaf/subleaf contract. Risks/study notes: values are part of the guest/hypervisor ABI; mis-decoding feature bits changes timer, MSI destination ID, or event-channel behavior.

## `sources/bpf-next/arch/x86/include/asm/xen/events.h`
Purpose: thin Xen event-channel/IPI helper header for x86. Important symbols: `enum ipi_vector`, `xen_irqs_disabled()`, `xchg_xen_ulong`, `xen_support_evtchn_rebind()`, globals `xen_have_vector_callback` and `xen_percpu_upcall`. Dependencies/integration: depends on Xen domain helpers from `<xen/xen.h>` and x86 IRQ flag helpers; used by Xen interrupt/event delivery code. Risks/study notes: `xen_support_evtchn_rebind()` embeds HVM-vs-PV policy, so callers must not assume rebind support on HVM without vector callbacks.

## `sources/bpf-next/arch/x86/include/asm/xen/hypercall.h`
Purpose: x86 Xen hypercall frontend, implementing calling conventions, inline wrappers, multicall builders, and SMAP-safe privileged calls. Important symbols: `_hypercall0..4`, `xen_single_call()`, `privcmd_call()`, `HYPERVISOR_*` wrappers, `MULTI_*` helpers, `DECLARE_STATIC_CALL(xen_hypercall, ...)`. Dependencies/integration: depends on Xen public interfaces, x86 asm constraints, static-call trampolines, SMAP `STAC/CLAC`, and tracing via `trace_xen_mc_entry`; this is the main bridge from Linux guest code to Xen hypervisor ABI. Risks/study notes: extremely register- and arch-sensitive; small constraint/clobber mistakes can silently corrupt calls, and PV-only wrappers are gated by `CONFIG_XEN_PV`.

## `sources/bpf-next/arch/x86/include/asm/xen/hypervisor.h`
Purpose: small Xen guest runtime header exposing shared boot structures, CPUID-base detection, lazy mode state, and a few config-dependent hooks. Important symbols: `HYPERVISOR_shared_info`, `xen_start_info`, `xen_cpuid_base()`, `enum xen_lazy_mode`, `enter_lazy()`, `leave_lazy()`, `xen_sanitize_proc_cap_bits()`. Dependencies/integration: relies on processor/bug helpers and Xen start/shared-info structures; used by Xen guest boot, CPU hotplug, PVH init, and batched MMU/CPU update paths. Risks/study notes: lazy-mode bookkeeping is per-CPU and guarded by `BUG_ON`, so misuse is logic-fatal rather than recoverable.

## `sources/bpf-next/arch/x86/include/asm/xen/interface.h`
Purpose: primary x86 Xen public guest ABI header, covering guest-handle types, trap tables, shared-info layout, vCPU guest context, PMU context, and emulated-instruction prefixing. Important symbols: `DEFINE_GUEST_HANDLE*`, `set_xen_guest_handle`, `struct trap_info`, `struct arch_shared_info`, `struct vcpu_guest_context`, `struct xen_pmu_arch`, `XEN_CPUID`. Dependencies/integration: includes arch-specific 32/64 subheaders and `pvclock-abi`; consumed by both guest kernel code and userspace/hypervisor-facing tooling. Risks/study notes: structure layout is ABI-critical, with conditional fields and packed semantics; guest-handle behavior differs between Xen-internal and non-`__XEN__` builds.

## `sources/bpf-next/arch/x86/include/asm/xen/interface_32.h`
Purpose: 32-bit x86 Xen ABI supplement defining selectors, trap instruction, virtual address windows, register layout, callbacks, and CR3 packing. Important symbols: `FLAT_*` selectors, `TRAP_INSTR`, `struct cpu_user_regs`, `XEN_CALLBACK`, `xen_pfn_to_cr3()`. Dependencies/integration: included only from `interface.h` on `CONFIG_X86_32`; shapes 32-bit PV guest context and hypercall/trap conventions. Risks/study notes: CR3 packing is non-obvious and required for >4G page-directory addresses; any consumer treating CR3 as raw PFN/phys breaks.

## `sources/bpf-next/arch/x86/include/asm/xen/interface_64.h`
Purpose: 64-bit x86 Xen ABI supplement defining selectors, hypervisor virtual ranges, segment-base ops, iret/sysret semantics, register layout, and callback representation. Important symbols: `FLAT_*`, `SEGBASE_*`, `VGCF_in_syscall`, `struct iret_context`, `struct cpu_user_regs`, `xen_pfn_to_cr3()`. Dependencies/integration: included from `interface.h` for 64-bit guests; drives low-level return paths and vCPU state save/restore semantics. Risks/study notes: comments encode subtle syscall/iret return rules and segmented-context behavior; those rules matter for signal, entry, and PV return correctness.

## `sources/bpf-next/arch/x86/include/asm/xen/page.h`
Purpose: Xen/x86 page and PFN/MFN translation layer, including safe mapping-table access and guest/foreign/identity frame handling. Important symbols: `xmaddr_t`, `xpaddr_t`, `XEN_PTE_MFN_MASK`, `__pfn_to_mfn()`, `pfn_to_mfn()`, `mfn_to_pfn()`, `set_foreign_p2m_mapping()`, `xen_safe_{read,write}_ulong()`. Dependencies/integration: ties Linux MM/page-table types to Xen p2m/m2p state and grant-table mappings; used broadly in Xen PV memory management and DMA/address translation. Risks/study notes: identity/foreign indicator bits are semantic, not cosmetic; callers that bypass masking can mis-handle foreign or MMIO pages.

## `sources/bpf-next/arch/x86/include/asm/xen/pci.h`
Purpose: config-gated Xen PCI init and MSI frontend interface declarations. Important symbols: `pci_xen_init()`, `pci_xen_hvm_init()`, `pci_xen_initial_domain()`, `struct xen_pci_frontend_ops`, `xen_pci_frontend_enable_{msi,msix}()`. Dependencies/integration: bridges generic PCI/MSI code to Xen pcifront when `CONFIG_PCI_XEN` and optionally `CONFIG_XEN_PV_DOM0`/`CONFIG_PCI_MSI` are enabled. Risks/study notes: most helpers degrade to `-ENOSYS`/`-1` stubs, so callers must tolerate absent Xen PCI frontend support.

## `sources/bpf-next/arch/x86/include/asm/xen/swiotlb-xen.h`
Purpose: declarations for Xen-specific SWIOTLB/contiguous-memory DMA helpers. Important symbols: `xen_swiotlb_fixup()`, `xen_create_contiguous_region()`, `xen_destroy_contiguous_region()`. Dependencies/integration: used by Xen DMA/IOMMU paths that need bounce buffers or contiguous machine mappings. Risks/study notes: only prototypes are visible here; semantics depend on matching implementation and are relevant to DMA addressability limits.

## `sources/bpf-next/arch/x86/include/asm/xen/trace_types.h`
Purpose: tiny shared enum/type header for Xen multicall tracing/state accounting. Important symbols: `enum xen_mc_flush_reason`, `enum xen_mc_extend_args`, `xen_mc_callback_fn_t`. Dependencies/integration: intended for tracepoints and multicall batching code. Risks/study notes: lightweight, but the enums codify reason taxonomy that tracing/diagnostics likely assume is stable.

## `sources/bpf-next/arch/x86/include/uapi/asm/Kbuild`
Purpose: Kbuild fragment marking generated UAPI syscall-number headers for x86 variants. Important symbols/config: `generated-y += unistd_32.h`, `unistd_64.h`, `unistd_x32.h`. Dependencies/integration: part of exported-header generation; feeds userspace-visible syscall header production. Risks/study notes: wrong generation list would break installed UAPI completeness for one ABI.

## `sources/bpf-next/arch/x86/include/uapi/asm/a.out.h`
Purpose: minimal UAPI definition for legacy `a.out` executable headers. Important symbols: `struct exec`, `N_TRSIZE`, `N_DRSIZE`, `N_SYMSIZE`. Dependencies/integration: userspace ABI compatibility only; likely referenced by old loaders/tooling rather than modern kernel internals. Risks/study notes: legacy layout must not drift even if practically obsolete.

## `sources/bpf-next/arch/x86/include/uapi/asm/amd_hsmp.h`
Purpose: UAPI for AMD HSMP mailbox messages and metrics-table access. Important symbols: `enum hsmp_message_ids`, `struct hsmp_message`, `enum hsmp_proto_versions`, `hsmp_msg_desc_table[]`, `struct hsmp_metric_table`, `HSMP_IOCTL_CMD`. Dependencies/integration: userspace/kernel contract for an ioctl-driven management interface, with packed layout and message metadata embedded in-header. Risks/study notes: protocol is versioned and table-driven; consumers must align `msg_id`, `num_args`, and `response_sz`, and packed layout is ABI-critical.

## `sources/bpf-next/arch/x86/include/uapi/asm/auxvec.h`
Purpose: x86-specific ELF auxiliary vector constants. Important symbols: `AT_SYSINFO`, `AT_SYSINFO_EHDR`, `AT_VECTOR_SIZE_ARCH`. Dependencies/integration: used by exec/vDSO/userspace ABI code; `AT_VECTOR_SIZE_ARCH` is config-sensitive for compat vs native x86-64. Risks/study notes: tiny but ABI-visible; wrong count or IDs would mis-size auxvec handling.

## `sources/bpf-next/arch/x86/include/uapi/asm/bitsperlong.h`
Purpose: selects `__BITS_PER_LONG` for x86, including x32 exception handling. Important symbols: `__BITS_PER_LONG`. Dependencies/integration: exported to userspace headers and generic type machinery via `asm-generic/bitsperlong.h`. Risks/study notes: x32 is intentionally 32-bit long on x86-64; code must not equate `__x86_64__` with 64-bit `long`.

## `sources/bpf-next/arch/x86/include/uapi/asm/boot.h`
Purpose: exposes boot-time VGA mode constants. Important symbols: `NORMAL_VGA`, `EXTENDED_VGA`, `ASK_VGA`. Dependencies/integration: boot protocol/userspace tooling can use these sentinel values in setup structures. Risks/study notes: simple UAPI constants; semantics live elsewhere.

## `sources/bpf-next/arch/x86/include/uapi/asm/bootparam.h`
Purpose: core x86 boot protocol UAPI, defining `setup_header`, `boot_params`, boot flags, EFI/EDID fields, zeropage layout, and subarch IDs. Important symbols: `struct setup_header`, `struct boot_params`, `E820_MAX_ENTRIES_ZEROPAGE`, `enum x86_hardware_subarch`, `XLF_*`, `LOADED_HIGH`, `KASLR_FLAG`. Dependencies/integration: shared between bootloaders, decompressor, kernel entry, Xen PV boot, and firmware handoff logic. Risks/study notes: this is a hard external ABI with packed offsets called out in comments; any field interpretation must respect exact layout and protocol versioning.

## `sources/bpf-next/arch/x86/include/uapi/asm/byteorder.h`
Purpose: x86 UAPI byte order selection. Important symbols: inclusion of little-endian byteorder. Dependencies/integration: confirms x86 userspace ABI is little-endian through generic helpers. Risks/study notes: none beyond ABI immutability.

## `sources/bpf-next/arch/x86/include/uapi/asm/debugreg.h`
Purpose: UAPI constants for x86 debug registers DR0-DR7 and their bitfields. Important symbols: `DR_STATUS`, `DR_CONTROL`, trap bits, `DR6_RESERVED`, `DR_RW_*`, `DR_LEN_*`, `DR_CONTROL_RESERVED`. Dependencies/integration: used by ptrace/debuggers/perf-like tooling and kernel-user interfaces around hardware breakpoints. Risks/study notes: comments note architectural evolution of DR6 bits; legacy macro names persist despite changed semantics.

## `sources/bpf-next/arch/x86/include/uapi/asm/e820.h`
Purpose: UAPI for BIOS/EFI memory map entries and region-type constants. Important symbols: `E820MAX`, `E820_RAM`, `E820_RESERVED_KERN`, `struct e820entry`, `struct e820map`, ISA/BIOS address constants. Dependencies/integration: used in boot protocol, kexec/setup-data, firmware parsers, and userspace tools interpreting x86 memory maps. Risks/study notes: `E820_X_MAX` differs for kernel vs userspace; persistent-memory legacy types (`E820_PRAM`) are explicitly non-standard.

## `sources/bpf-next/arch/x86/include/uapi/asm/elf.h`
Purpose: exposes x86 ELF extended-feature component metadata layout. Important symbols: `struct x86_xfeat_component`, `_Static_assert(...)`. Dependencies/integration: likely tied to ELF notes/core dumps or xstate metadata consumed by userspace. Risks/study notes: alignment/assertion shows layout stability matters; fields map feature type/size/offset/flags explicitly.

## `sources/bpf-next/arch/x86/include/uapi/asm/hw_breakpoint.h`
Purpose: placeholder UAPI header for hardware breakpoint interface. Important symbols: none. Dependencies/integration: exists to satisfy include paths and header symmetry. Risks/study notes: no content here; actual breakpoint ABI lives in other headers such as `debugreg.h`.

## `sources/bpf-next/arch/x86/include/uapi/asm/hwcap2.h`
Purpose: x86 HWCAP2 bit definitions exported to userspace. Important symbols: `HWCAP2_RING3MWAIT`, `HWCAP2_FSGSBASE`. Dependencies/integration: read from auxiliary vectors or libc CPU capability layers. Risks/study notes: bit meanings reflect kernel policy, not just hardware presence.

## `sources/bpf-next/arch/x86/include/uapi/asm/ist.h`
Purpose: UAPI structure for Intel SpeedStep Technology BIOS interface info. Important symbols: `struct ist_info`. Dependencies/integration: embedded in `boot_params`; exposed for boot/firmware interfacing. Risks/study notes: simple fixed layout.

## `sources/bpf-next/arch/x86/include/uapi/asm/kvm.h`
Purpose: main x86 KVM UAPI header, spanning register state, interrupt chips, CPUID/MSR interfaces, debug/fpu/xsave state, nested virtualization, Xen-on-KVM, SEV/SNP, TDX, and many x86-specific capabilities. Important symbols: `struct kvm_regs/sregs/xsave/vcpu_events`, `KVM_XEN_*`, `enum sev_cmd_id`, `struct kvm_nested_state`, `enum kvm_tdx_cmd_id`, numerous quirk/feature flags. Dependencies/integration: definitive ioctl ABI for userspace VMMs on x86, interfacing with both generic KVM core and vendor-specific virtualization/encryption extensions. Risks/study notes: high ABI surface with many flexible arrays and config-style flags; pay attention to reserved fields, size negotiation, and capability-gated subsets.

## `sources/bpf-next/arch/x86/include/uapi/asm/kvm_para.h`
Purpose: paravirtual KVM guest ABI definitions: CPUID leaves, MSRs, steal-time, async PF, MMU ops, PV EOI, migration control. Important symbols: `KVM_CPUID_SIGNATURE`, `KVM_FEATURE_*`, `MSR_KVM_*`, `struct kvm_steal_time`, `struct kvm_mmu_op_*`, `struct kvm_vcpu_pv_apf_data`. Dependencies/integration: consumed by guest kernels and paravirt libraries, not by VMM control plane directly. Risks/study notes: CPUID feature bits must gate MSR/hypercall use; some facilities have legacy and “_NEW” MSRs.

## `sources/bpf-next/arch/x86/include/uapi/asm/kvm_perf.h`
Purpose: helper header for perf tooling around KVM x86 exits. Important symbols: includes `svm.h`, `vmx.h`, `kvm.h`; defines `DECODE_STR_LEN`, `VCPU_ID`, `KVM_ENTRY_TRACE`, `KVM_EXIT_TRACE`, `KVM_EXIT_REASON`. Dependencies/integration: intended for userspace perf decode scripts/tools correlating tracepoints with VMX/SVM exit reasons. Risks/study notes: mostly naming glue.

## `sources/bpf-next/arch/x86/include/uapi/asm/ldt.h`
Purpose: UAPI for `modify_ldt` and x86 LDT entry description. Important symbols: `LDT_ENTRIES`, `LDT_ENTRY_SIZE`, `struct user_desc`, `MODIFY_LDT_CONTENTS_*`. Dependencies/integration: used by libc, Wine/DOSEMU, old TLS setups, and compat workloads. Risks/study notes: 64-bit comment warns that many fields are ignored or restricted; `lm` handling for 32-bit-origin descriptors is a compatibility trap.

## `sources/bpf-next/arch/x86/include/uapi/asm/mce.h`
Purpose: UAPI record format and ioctls for machine check error logs. Important symbols: `struct mce`, `MCE_GET_RECORD_LEN`, `MCE_GET_LOG_LEN`, `MCE_GETCLEAR_FLAGS`. Dependencies/integration: shared with userspace tools like `mcelog`; comments stress append-only layout discipline. Risks/study notes: field offsets are compatibility-sensitive and vendor-specific expansion is forbidden.

## `sources/bpf-next/arch/x86/include/uapi/asm/mman.h`
Purpose: x86-specific `mmap()` flags layered onto generic memory-map UAPI. Important symbols: `MAP_32BIT`, `MAP_ABOVE4G`. Dependencies/integration: consumed by libc/userspace, then interpreted by x86 mm code. Risks/study notes: arch-only flags alter placement policy and are not portable.

## `sources/bpf-next/arch/x86/include/uapi/asm/msgbuf.h`
Purpose: x32-specific SysV message-queue structure override; generic headers are used for other ABIs. Important symbols: `struct msqid64_ds` under `__x86_64__ && __ILP32__`. Dependencies/integration: preserves x32 binary layout compatibility with x86_64 kernel expectations. Risks/study notes: conditional structure selection is the whole point; code handling x32 must not assume generic 32-bit layout.

## `sources/bpf-next/arch/x86/include/uapi/asm/msr.h`
Purpose: ioctl interface for reading/writing MSRs via device nodes. Important symbols: `X86_IOC_RDMSR_REGS`, `X86_IOC_WRMSR_REGS`. Dependencies/integration: userspace utilities interact with kernel MSR driver using these command numbers and register-array payloads. Risks/study notes: intentionally minimal but privileged and hardware-sensitive.

## `sources/bpf-next/arch/x86/include/uapi/asm/mtrr.h`
Purpose: UAPI for MTRR manipulation and introspection. Important symbols: `struct mtrr_sentry/gentry`, `struct mtrr_var_range`, `MTRRIOC_*`, `MTRR_TYPE_*`, `MTRRphysBase_MSR()`. Dependencies/integration: used by X servers/low-level system tools and kernel MTRR driver; layout differs between i386 and x86-64. Risks/study notes: comments explicitly warn that 64-bit structure ordering differs and compat emulation handles translation.

## `sources/bpf-next/arch/x86/include/uapi/asm/perf_regs.h`
Purpose: register enumeration for x86 perf sample register capture. Important symbols: `enum perf_event_x86_regs`, `PERF_REG_X86_{32,64,XMM}_MAX`, `PERF_REG_EXTENDED_MASK`. Dependencies/integration: perf ABI between kernel sampling and userspace decoders. Risks/study notes: XMM regs consume two bit positions because they are 128-bit, which matters when building masks.

## `sources/bpf-next/arch/x86/include/uapi/asm/posix_types.h`
Purpose: ABI selector for x86 POSIX base types across i386, x32, and x86-64. Important symbols: include dispatch to `posix_types_{32,x32,64}.h`. Dependencies/integration: foundational UAPI type plumbing used transitively by many headers. Risks/study notes: small but central; wrong dispatch breaks broad ABI layout.

## `sources/bpf-next/arch/x86/include/uapi/asm/posix_types_32.h`
Purpose: 32-bit x86 overrides for legacy kernel scalar types before including generic POSIX types. Important symbols: `__kernel_mode_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_old_dev_t`. Dependencies/integration: feeds 32-bit userspace structure layouts. Risks/study notes: namespace macro redefinitions are deliberate UAPI patterning.

## `sources/bpf-next/arch/x86/include/uapi/asm/posix_types_64.h`
Purpose: x86-64 overrides for old uid/gid/dev types before generic POSIX types. Important symbols: `__kernel_old_uid_t`, `__kernel_old_gid_t`, `__kernel_old_dev_t`. Dependencies/integration: supports old ABI fields in structures like `stat`. Risks/study notes: only a few legacy types differ here.

## `sources/bpf-next/arch/x86/include/uapi/asm/posix_types_x32.h`
Purpose: x32-specific long-sized type overrides layered on top of 64-bit definitions. Important symbols: `__kernel_long_t`, `__kernel_ulong_t`. Dependencies/integration: used to express ILP32 userspace atop x86-64 kernel ABI conventions. Risks/study notes: x32’s mixed model is easy to mishandle if code assumes “64-bit kernel == 64-bit long”.

## `sources/bpf-next/arch/x86/include/uapi/asm/prctl.h`
Purpose: x86 `arch_prctl` command-number UAPI, covering FS/GS, CPUID control, xcomp permissions, tagged addressing, VDSO mapping, and shadow stack. Important symbols: `ARCH_SET_FS/GS`, `ARCH_GET/SET_CPUID`, `ARCH_REQ_XCOMP_*`, `ARCH_SHSTK_*`. Dependencies/integration: consumed by libc/runtime code and implemented in x86 arch syscall handling. Risks/study notes: numeric namespace is stable ABI; feature groups are heterogeneous and capability-dependent.

## `sources/bpf-next/arch/x86/include/uapi/asm/processor-flags.h`
Purpose: exported architectural bit definitions for EFLAGS, CR0/CR3/CR4/CR8, plus some historic CPU config registers. Important symbols: `X86_EFLAGS_*`, `X86_CR0_*`, `X86_CR3_*`, `X86_CR4_*`, `CR0_STATE`. Dependencies/integration: used widely by userspace tools, assemblers, and kernel UAPI consumers needing architectural flag constants. Risks/study notes: includes newer bits like LAM/FRED, so consumers should not assume old-width semantics.

## `sources/bpf-next/arch/x86/include/uapi/asm/ptrace-abi.h`
Purpose: x86 ptrace register offsets and request numbers. Important symbols: i386 register indices, x86-64 frame offsets, `PTRACE_GETREGS`, `PTRACE_ARCH_PRCTL`, `PTRACE_SYSEMU*`, `PTRACE_SINGLEBLOCK`. Dependencies/integration: debugger ABI and low-level register access conventions. Risks/study notes: 64-bit offsets only apply in assembler/frame-offset contexts; comments distinguish callee-preserved vs always-saved registers.

## `sources/bpf-next/arch/x86/include/uapi/asm/ptrace.h`
Purpose: user-visible `struct pt_regs` layouts for x86 plus inclusion of ptrace ABI and flag definitions. Important symbols: `struct pt_regs` for i386 and x86-64. Dependencies/integration: used by userspace debuggers, tracers, and signal/exception tooling. Risks/study notes: excluded from `__KERNEL__`; layout must match low-level entry/save frames exactly.

## `sources/bpf-next/arch/x86/include/uapi/asm/sembuf.h`
Purpose: x86 SysV semaphore ABI structure with arch-specific padding rules. Important symbols: `struct semid64_ds`. Dependencies/integration: used by semaphore syscalls/IPC tooling; distinguishes i386 from x86_64/x32 padding semantics. Risks/study notes: comments note historical x86_64/x32 incompatibility with generic padding, so structure layout is intentionally odd.

## `sources/bpf-next/arch/x86/include/uapi/asm/setup.h`
Purpose: placeholder UAPI header. Important symbols: none. Dependencies/integration: may exist for include compatibility. Risks/study notes: no substantive content in this subset.

## `sources/bpf-next/arch/x86/include/uapi/asm/setup_data.h`
Purpose: extensible boot setup-data UAPI defining tagged payload nodes, indirect payloads, boot E820 entries, Jailhouse handoff, IMA carryover, and kexec handover metadata. Important symbols: `SETUP_*` type IDs, `struct setup_data`, `struct setup_indirect`, `struct boot_e820_entry`, `struct jailhouse_setup_data`, `struct kho_data`. Dependencies/integration: paired with `bootparam.h` and bootloader/kernel handoff logic. Risks/study notes: setup type numbers are protocol ABI; indirect flagging and packed substructures matter for parsers.

## `sources/bpf-next/arch/x86/include/uapi/asm/sgx.h`
Purpose: SGX userspace ABI for enclave lifecycle ioctls and vDSO enclave entry context. Important symbols: `SGX_IOC_*`, `struct sgx_enclave_{create,add_pages,init,...}`, `struct sgx_enclave_run`, `sgx_enclave_user_handler_t`, `vdso_sgx_enter_enclave_t`. Dependencies/integration: bridges userspace runtimes to SGX driver and vDSO entry helper. Risks/study notes: comments document nuanced control-flow/ABI caveats around `__vdso_sgx_enter_enclave()` and enclave exits; reserved fields should remain untouched.

## `sources/bpf-next/arch/x86/include/uapi/asm/shmbuf.h`
Purpose: x32-specific SysV shared-memory ABI structures, otherwise deferring to generic headers. Important symbols: `struct shmid64_ds`, `struct shminfo64`. Dependencies/integration: preserves x32 layout compatibility. Risks/study notes: another mixed-ABI header where only x32 diverges.

## `sources/bpf-next/arch/x86/include/uapi/asm/sigcontext.h`
Purpose: comprehensive x86 signal-context ABI, including 32/64-bit sigcontext, legacy/new fpstate layouts, xstate extension markers, and user-visible compatibility aliases. Important symbols: `FP_XSTATE_MAGIC1/2`, `struct _fpstate_{32,64}`, `struct _xstate`, `struct sigcontext_{32,64}`, userland `struct sigcontext`. Dependencies/integration: central to signal delivery/return, core dumps, debuggers, and libc unwinding. Risks/study notes: highly compatibility-sensitive, with comments documenting historical quirks and how extended xstate is discovered in-band.

## `sources/bpf-next/arch/x86/include/uapi/asm/sigcontext32.h`
Purpose: legacy include shim for 32-bit sigcontext definitions. Important symbols: includes `asm/sigcontext.h`. Dependencies/integration: preserves old include paths. Risks/study notes: no independent content.

## `sources/bpf-next/arch/x86/include/uapi/asm/siginfo.h`
Purpose: x86 siginfo ABI adjustments, mainly for x32 clock type/alignment. Important symbols: `__ARCH_SI_CLOCK_T`, `__ARCH_SI_ATTRIBUTES` under x32. Dependencies/integration: feeds `asm-generic/siginfo.h` with arch overrides. Risks/study notes: only x32 differs; alignment mismatches here would break signal ABI.

## `sources/bpf-next/arch/x86/include/uapi/asm/signal.h`
Purpose: x86 signal-number and signal-structure UAPI. Important symbols: signal constants, `SIGRTMIN/MAX`, `SA_RESTORER`, `MINSIGSTKSZ`, `SIGSTKSZ`, `struct sigaction`, `stack_t`. Dependencies/integration: shared with libc and user programs; includes generic signal-def extensions. Risks/study notes: i386 and x86-64 `struct sigaction` layouts differ; this is core userspace ABI.

## `sources/bpf-next/arch/x86/include/uapi/asm/stat.h`
Purpose: x86 `stat` ABI definitions across i386, x86-64, and legacy compat forms. Important symbols: `struct stat`, `struct stat64` on i386, `struct __old_kernel_stat`, `INIT_STRUCT_STAT_PADDING`. Dependencies/integration: userspace filesystem ABI and compat syscall translation. Risks/study notes: padding is explicit and must be initialized; i386 has broken-ino legacy baggage called out via `STAT64_HAS_BROKEN_ST_INO`.

## `sources/bpf-next/arch/x86/include/uapi/asm/statfs.h`
Purpose: x86 override for compat `statfs64` packing before using generic definitions. Important symbols: `ARCH_PACK_COMPAT_STATFS64`. Dependencies/integration: affects compat ABI layout on x86. Risks/study notes: packed/aligned(4) is explicitly required because x86_64 ABI would otherwise add end padding.

## `sources/bpf-next/arch/x86/include/uapi/asm/svm.h`
Purpose: AMD SVM exit-code and VMGEXIT UAPI definitions plus reason დეკoding tables. Important symbols: `SVM_EXIT_*`, `SVM_VMGEXIT_*`, `SVM_EXIT_REASONS`, `SVM_VMGEXIT_TERM_REASON(...)`. Dependencies/integration: used by KVM tooling, tracing, and code that needs stable symbolic names for SVM exits, including SEV-ES/SNP guest requests. Risks/study notes: numeric values are architectural/ABI-facing; VMGEXIT space blends hardware and software-defined events.

## `sources/bpf-next/arch/x86/include/uapi/asm/swab.h`
Purpose: x86 inline byte-swap implementations for 32- and 64-bit values. Important symbols: `__arch_swab32()`, `__arch_swab64()`. Dependencies/integration: low-level UAPI helper used by generic endian machinery. Risks/study notes: i386 64-bit swap uses split-register asm; correctness depends on exact inline-asm constraints.

## `sources/bpf-next/arch/x86/include/uapi/asm/ucontext.h`
Purpose: x86 ucontext flags for signal frame extensions and strict SS restoration behavior. Important symbols: `UC_FP_XSTATE`, `UC_SIGCONTEXT_SS`, `UC_STRICT_RESTORE_SS`. Dependencies/integration: supplements `asm-generic/ucontext.h` and pairs with `sigcontext.h` semantics. Risks/study notes: comments describe nuanced compatibility behavior for 64-bit signal return from segmented contexts.

## `sources/bpf-next/arch/x86/include/uapi/asm/unistd.h`
Purpose: x86 syscall-number dispatcher header with x32 syscall-bit definition and ABI-specific includes. Important symbols: `__X32_SYSCALL_BIT`. Dependencies/integration: userspace syscall macros and generated `unistd_{32,64,x32}.h` headers from Kbuild. Risks/study notes: x32 tagging is semantic, and user code sometimes expects `int`-typed macros.

## `sources/bpf-next/arch/x86/include/uapi/asm/vm86.h`
Purpose: UAPI for vm86 mode execution, return codes, request codes, and register/frame layouts. Important symbols: `VM86_*` return/request macros, `struct vm86_regs`, `struct vm86_struct`, `struct vm86plus_struct`. Dependencies/integration: old DOS/BIOS-emulation style userspace tooling and corresponding kernel vm86 support. Risks/study notes: legacy interface with packed semantics around virtual interrupt flags and debugger hooks.

## `sources/bpf-next/arch/x86/include/uapi/asm/vmx.h`
Purpose: Intel VMX exit-reason UAPI definitions and decode tables. Important symbols: `EXIT_REASON_*`, `VMX_EXIT_REASONS_FAILED_VMENTRY`, `VMX_EXIT_REASONS`, `VMX_ABORT_*`. Dependencies/integration: used by KVM/perf/tracing/userspace decoders needing stable symbolic exit names. Risks/study notes: reason flags and base reasons are separate; tooling should mask/interpret appropriately.

## `sources/bpf-next/arch/x86/include/uapi/asm/vsyscall.h`
Purpose: defines legacy vsyscall function indices and fixed mapping address. Important symbols: `enum vsyscall_num`, `VSYSCALL_ADDR`. Dependencies/integration: relates to legacy x86-64 userspace ABI and vDSO/vsyscall emulation. Risks/study notes: old but ABI-visible fixed-address contract.

## `sources/bpf-next/arch/x86/kernel/Makefile`
Purpose: build manifest for `arch/x86/kernel`, selecting objects, per-file instrumentation exclusions, and conditional subdirectories. Important symbols/config: `obj-y/obj-$(CONFIG_...)` lists, `KASAN_SANITIZE_*`, `KCOV_INSTRUMENT_*`, `CFLAGS_REMOVE_*`, `CFLAGS_head32.o/head64.o`. Dependencies/integration: encodes x86 kernel composition and special handling for fragile early-boot, unwind, kexec, tracing, and sanitizer interactions. Risks/study notes: comments document why instrumentation is disabled for specific files; these are valuable when analyzing missing coverage or sanitizer blind spots.

## `sources/bpf-next/arch/x86/kernel/acpi/Makefile`
Purpose: build manifest for x86 ACPI arch support. Important symbols/config: `obj-$(CONFIG_ACPI) += boot.o`, sleep/APEI/CPPC/MADT conditionals, and `ifneq ($(CONFIG_ACPI_PROCESSOR),)` gating `cstate.o`. Dependencies/integration: wires ACPI arch pieces into the x86 build based on config. Risks/study notes: useful for scoping which ACPI codepaths even exist in a given configuration.

## `sources/bpf-next/arch/x86/kernel/acpi/apei.c`
Purpose: x86 APEI hooks for corrected machine-check firmware-first enablement and CPER error reporting. Important symbols: `arch_apei_enable_cmcff()`, `arch_apei_report_mem_error()`, `arch_apei_report_x86_error()`, calls to `mce_save_apei_thr_limit()`, `mce_disable_bank()`, `apei_mce_report_mem_error()`, `apei_smca_report_x86_error()`. Dependencies/integration: depends on ACPI HEST structures and x86 MCE/SMCA support, and plugs into generic APEI via arch callbacks. Risks/study notes: behavior is heavily `CONFIG_X86_MCE`-gated; `arch_apei_enable_cmcff()` returns `1` in most cases to stop/indicate parsing progress, so callers need to understand that nonzero is not simple failure here.
