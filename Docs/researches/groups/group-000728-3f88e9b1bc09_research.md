## `sources/bpf-next/arch/arm64/include/asm/kernel-pgtable.h`
- Purpose: sizes the early arm64 kernel and idmap page-table allocations before the full MM subsystem exists, especially for the swapper page tables and identity map used during boot/relocation.
- Key symbols/config: `SWAPPER_BLOCK_SHIFT`, `SWAPPER_SKIP_LEVEL`, `SWAPPER_PGTABLE_LEVELS`, `IDMAP_LEVELS`, `EARLY_PAGES()`, `INIT_DIR_SIZE`, `INIT_IDMAP_DIR_SIZE`; behavior pivots on `PMD_SIZE`, `MIN_KIMG_ALIGN`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_RELOCATABLE`, and `SEGMENT_ALIGN`.
- Integration/risk/study: depends on `boot.h`, `pgtable-hwdef.h`, `sparsemem.h`, and address constants like `KIMAGE_VADDR`; the macros encode boot-time alignment assumptions, so page-size changes, relocatable kernels, or segment layout changes can silently alter required bootstrap memory.

## `sources/bpf-next/arch/arm64/include/asm/kexec.h`
- Purpose: arm64 kexec/crashdump ABI surface, defining address limits, register capture, and arm64-specific `kimage` state for normal and file-based kexec.
- Key symbols/config: `KEXEC_*_MEMORY_LIMIT` are all unlimited on arm64, `KEXEC_ARCH` is `KEXEC_ARCH_AARCH64`, and `crash_setup_regs()` either copies `oldregs` or snapshots GPRs/PSTATE/PC via inline asm; `struct kimage_arch` carries DTB, relocation, EL2 vectors, TTBRs, and offset/T0SZ state.
- Integration/risk/study: conditional exports hinge on `CONFIG_CRASH_DUMP`, `CONFIG_HIBERNATION`, `CONFIG_KEXEC_CORE`, `CONFIG_KEXEC_FILE`; the inline asm hardcodes `pt_regs` layout assumptions, so register-format drift would break panic-kernel handoff.

## `sources/bpf-next/arch/arm64/include/asm/kfence.h`
- Purpose: arm64 KFENCE hooks for protecting/unprotecting guard pages and gating direct-map manipulation during early init.
- Key symbols/config: `kfence_protect_page()` flips page validity with `set_memory_valid(addr, 1, !protect)`; `arm64_kfence_can_set_direct_map()` is suppressed while `kfence_early_init` is true.
- Integration/risk/study: depends on `set_memory.h`; behavior is tiny but architecture-specific because it relies on arm64 direct-map attribute changes, and early-init timing is the main risk.

## `sources/bpf-next/arch/arm64/include/asm/kgdb.h`
- Purpose: describes arm64 KGDB breakpoint hooks and the GDB remote register packet layout expected by most AArch64 GDB versions.
- Key symbols/config: `arch_kgdb_breakpoint()` emits `brk` with `KGDB_COMPILED_DBG_BRK_IMM`; register sizing macros `_GP_REGS`, `_FP_REGS`, `DBG_MAX_REG_NUM`, `BUFMAX`, `NUMREGBYTES` encode the remote protocol’s 32-bit `PSTATE` convention.
- Integration/risk/study: depends on `ptrace.h` and `debug-monitors.h`; the long comment matters because kernel-internal state is 64-bit but KGDB intentionally matches the historical remote protocol, so custom GDB register descriptions may be needed for incompatible clients.

## `sources/bpf-next/arch/arm64/include/asm/kprobes.h`
- Purpose: arm64 kprobes ABI: per-CPU control state, trampoline declarations, and trap handlers for probes, single-step, and kretprobes.
- Key symbols/config: `MAX_INSN_SIZE` is 2, `__ARCH_WANT_KPROBES_INSN_SLOT` requests arch instruction slots, `struct kprobe_ctlblk` tracks current probe state and IRQ flags, and handlers are declared with `__kprobes`.
- Integration/risk/study: depends on generic kprobes plus `ptrace.h`, `percpu.h`, and `asm/probes.h`; correctness is tightly coupled to breakpoint decode/emulation elsewhere, so instruction-size and trampoline assumptions are the main study point.

## `sources/bpf-next/arch/arm64/include/asm/kvm_arm.h`
- Purpose: central arm64 KVM architectural constants for EL2 control registers, VTCR/VTTBR math, fault-address handling, and debug/name tables.
- Key symbols/config: extensive `HCR_*` aliases map AArch32-era names onto `HCR_EL2_*`; `HCR_GUEST_FLAGS`, `HCR_HOST_NVHE_FLAGS`, `VTCR_EL2_*`, `ARM64_VTTBR_X()`, `PAR_TO_HPFAR()`, and exception/mode name tables define most of KVM’s stage-2 and trap policy.
- Integration/risk/study: depends on `esr.h`, `memory.h`, `sysreg.h`, `types.h`; the VTCR/VTTBR formulas and page-size-dependent `SL0` mapping are high-value study points because many later headers/functions assume them exactly.

## `sources/bpf-next/arch/arm64/include/asm/kvm_asm.h`
- Purpose: shared C/assembly interface for arm64 KVM hypervisor entry/exit, SMCCC function numbering, symbol indirection between VHE and nVHE, and EL2 save/restore helpers.
- Key symbols/config: exception codes (`ARM_EXCEPTION_*`), `enum __kvm_host_smccc_func`, `CHOOSE_{VHE,NVHE,HYP}_SYM`, per-CPU symbol helpers, `struct kvm_nvhe_init_params`, `struct kvm_nvhe_stacktrace_info`, and `__kvm_at()` with a custom `__kvm_ex_table`.
- Integration/risk/study: depends on `hyp_image.h`, `insn.h`, `virt.h`, `sysreg.h`; this is a key glue header between host C code and hyp assembly, and symbol-selection rules are easy to misuse, especially around early boot and protected KVM.

## `sources/bpf-next/arch/arm64/include/asm/kvm_define_hypevents.h`
- Purpose: adapts generic remote trace event machinery to arm64 KVM hyp events.
- Key symbols/config: sets `REMOTE_EVENT_INCLUDE_FILE` to `kvm_hypevents.h`, places records in `"_hyp_events"`, and maps `HYP_EVENT(...)` to `REMOTE_EVENT(...)`.
- Integration/risk/study: depends on `trace/define_remote_events.h`; small but important for build-time trace code generation, and section-name consistency matters for discovery by the tracing runtime.

## `sources/bpf-next/arch/arm64/include/asm/kvm_emulate.h`
- Purpose: inline helpers and declarations for KVM exception injection, syndrome decoding, guest register access, nested-virt context tests, endianness conversion, and HCR/HCRX setup.
- Key symbols/config: `enum exception_type`, `vcpu_reset_hcr()`, `vcpu_{get,set}_reg()`, `is_hyp_ctxt()`, `vserror_state_is_nested()`, syndrome helpers like `kvm_vcpu_dabt_get_rd()`, `kvm_is_write_fault()`, `vcpu_data_{guest_to_host,host_to_guest}()`, `kvm_incr_pc()`, `kvm_pend_exception()`, and `vcpu_set_hcrx()`.
- Integration/risk/study: depends on `kvm_host.h`, `kvm_arm.h`, `kvm_hyp.h`, `kvm_nested.h`, `esr.h`, `virt.h`; this header encodes much of KVM’s fast-path interpretation logic, so bugs here become architectural behavior bugs rather than local implementation bugs.

## `sources/bpf-next/arch/arm64/include/asm/kvm_host.h`
- Purpose: main arm64 KVM host-side type and helper header, defining VM/vCPU/MMU context structures, sysreg numbering, feature flags, hyp-call wrappers, and many small policy helpers.
- Key symbols/config: large structs `kvm_s2_mmu`, `kvm_arch`, `kvm_vcpu_arch`, `kvm_cpu_context`, `kvm_host_data`; flag machinery (`VCPU_*`, `PENDING_EXCEPTION`, `EXCEPT_*`), sysreg enum `vcpu_sysreg`, hyp-call macros `kvm_call_hyp*`, and feature helpers like `kvm_has_feat()` and `vcpu_has_feature()`.
- Integration/risk/study: this is the structural backbone for arm64 KVM and depends on most of the KVM subheaders plus VGIC/timer/PMU subsystems; key risks are layout coupling with assembly/VNCR offsets, flag races, and the distinction between memory-backed sysregs and live CPU state.

## `sources/bpf-next/arch/arm64/include/asm/kvm_hyp.h`
- Purpose: declares EL2-facing primitives for register access abstraction, VGIC/timer/sysreg switching, FPSIMD/SVE save/restore, PSCI handling, and nVHE bootstrap.
- Key symbols/config: `read_sysreg_el{0,1,2}` / `write_sysreg_el{0,1,2}` abstract VHE vs nVHE encodings; declarations cover `__guest_enter()`, VGIC save/restore, sysreg save/restore variants, panic paths, and exported sanitized ID register snapshots for nVHE.
- Integration/risk/study: depends on `kvm_host.h`, `alternative.h`, `sysreg.h`; the alternative-patched sysreg accessors are a core portability layer, and wrong EL encoding here would break world-switch correctness.

## `sources/bpf-next/arch/arm64/include/asm/kvm_hypevents.h`
- Purpose: declares the actual hyp trace events recorded for arm64 KVM.
- Key symbols/config: `enum hyp_enter_exit_reason` and three `HYP_EVENT`s: `hyp_enter`, `hyp_exit`, and `selftest`; event payloads are tiny (`reason`, `vcpu`, `id`) and use helper stringification functions supplied elsewhere.
- Integration/risk/study: included both by the hyp-side tracing code and the remote-event generator; the main study point is how host/hyp tracing shares event schema through macros.

## `sources/bpf-next/arch/arm64/include/asm/kvm_hyptrace.h`
- Purpose: metadata definitions for KVM hyp tracing buffers and event-ID tables.
- Key symbols/config: `struct hyp_trace_desc` wraps backing pages plus a `trace_buffer_desc`; `struct hyp_event_id` pairs a short ID with an `enabled` atomic; linker ranges `__hyp_events_*` and `__hyp_event_ids_*` expose discoverable sections.
- Integration/risk/study: depends on `linux/ring_buffer.h`; this is binary-layout-sensitive tracing metadata, so section placement and struct packing matter.

## `sources/bpf-next/arch/arm64/include/asm/kvm_mmu.h`
- Purpose: arm64 KVM MMU/hyp-mapping interface, covering hyp VA layout, host-to-hyp address conversion, stage-2 MMU lifecycle, cache/TLB maintenance, and helper rules for guest memory access.
- Key symbols/config: `__kern_hyp_va()`, `KVM_PHYS_SHIFT`, stage-2 init/map/unmap declarations, `__load_stage2()`, `kvm_get_vttbr()`, cache helpers `__clean_dcache_guest_page()` and `__invalidate_icache_guest_page()`, plus lock-mode differences for protected KVM.
- Integration/risk/study: depends on `mmu_context.h`, `kvm_emulate.h`, `kvm_host.h`, `kvm_pgtable.h`, `stage2_pgtable.h`; the VA-masking alternative patching and stage-2 cache/TLB ordering are the main correctness-sensitive areas.

## `sources/bpf-next/arch/arm64/include/asm/kvm_mte.h`
- Purpose: assembly-only world-switch helpers for guest/host MTE state in KVM.
- Key symbols/config: `mte_switch_to_guest` and `mte_switch_to_hyp` save/restore `RGSR_EL1` and `GCR_EL1` only when `CONFIG_ARM64_MTE` and `HCR_EL2.ATA` allow guest tag access; otherwise macros collapse to nothing.
- Integration/risk/study: depends on `sysreg.h`; it is tightly coupled to `kvm_cpu_context` offsets (`CPU_RGSR_EL1`, `CPU_GCR_EL1`) and EL2 control flow.

## `sources/bpf-next/arch/arm64/include/asm/kvm_nested.h`
- Purpose: nested virtualization helpers for translating EL2 state to EL1 views, managing nested stage-2 contexts, decoding TLBI operations, and walking guest-owned stage-1/stage-2 tables.
- Key symbols/config: `vcpu_has_nv()`, translation helpers like `translate_tcr_el2_to_tcr_el1()` and `translate_cptr_el2_to_cpacr_el1()`, `struct kvm_s2_trans`, `struct s1_walk_info/result`, `kvm_supported_tlbi_*()`, `decode_range_tlbi()`, and VNCR/TLB helpers.
- Integration/risk/study: depends on `kvm_emulate.h` and `kvm_pgtable.h`; this header concentrates nested-virt semantic translation, so the main risk is architectural mismatch between guest-visible EL2 behavior and host emulation.

## `sources/bpf-next/arch/arm64/include/asm/kvm_pgtable.h`
- Purpose: generic-ish arm64 KVM page-table API for hyp stage-1 and guest stage-2 mappings, including PTE format helpers, walk API, MM callbacks, and mapping/protection operations.
- Key symbols/config: PTE bit definitions (`KVM_PTE_*`), LPA2-aware address encode/decode, `struct kvm_pgtable_mm_ops`, `enum kvm_pgtable_prot`, `enum kvm_pgtable_walk_flags`, `struct kvm_pgtable`, and the full map/unmap/relax/young/walk API surface.
- Integration/risk/study: depends on `kvm_host.h`; this is the abstraction layer underlying both host hyp mappings and guest stage-2 tables, and the major study points are LPA2 handling, shared-walk rules, and break-before-make/TLB/cache semantics.

## `sources/bpf-next/arch/arm64/include/asm/kvm_pkvm.h`
- Purpose: pKVM-specific host-side interfaces and sizing helpers for protected hypervisor memory, VM creation, and stage-2 page-table operations.
- Key symbols/config: `KVM_MAX_PVMS`, `HYP_MEMBLOCK_REGIONS`, capability/ioctl filters `kvm_pkvm_{ext,ioctl}_allowed()`, memory sizing helpers like `hyp_vmemmap_pages()`, `hyp_s1_pgtable_pages()`, `host_s2_pgtable_pages()`, `hyp_ffa_proxy_pages()`, and pKVM-specific page-table entry points.
- Integration/risk/study: depends on FFA, memblock, scatterlist, `kvm_host.h`, `kvm_pgtable.h`; important because it exposes the resource budgeting logic for protected KVM, which is conservative and sensitive to page-table worst-case growth.

## `sources/bpf-next/arch/arm64/include/asm/kvm_ptrauth.h`
- Purpose: guest/host pointer-authentication save/restore helpers for KVM, in both assembly and C forms.
- Key symbols/config: assembly macros `ptrauth_{save,restore}_state`, `ptrauth_switch_to_{guest,hyp}` operate on APIA/APIB/APDA/APDB/APGA key pairs and gate on `HCR_API|HCR_APK`; C-side `ptrauth_save_keys()` snapshots the same registers into `kvm_cpu_context`.
- Integration/risk/study: depends on `sysreg.h` and KVM context offsets; ordering and offset assumptions are critical because these keys are security state, not optional debug state.

## `sources/bpf-next/arch/arm64/include/asm/kvm_types.h`
- Purpose: tiny arm64 KVM arch type/config header.
- Key symbols/config: only defines `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE` as 40.
- Integration/risk/study: this feeds generic KVM memory-cache sizing; small but ABI-relevant for allocator expectations.

## `sources/bpf-next/arch/arm64/include/asm/linkage.h`
- Purpose: arm64 assembly linkage policy, especially function alignment and BTI landing-pad insertion.
- Key symbols/config: `__ALIGN`, `__ALIGN_STR`, and overrides of `SYM_FUNC_START*` / `SYM_TYPED_FUNC_START` to prepend `bti c`.
- Integration/risk/study: depends on `assembler.h` in assembly mode; this is security/toolchain glue, and it assumes all PCS-conformant entry points should expose a BTI-compatible landing pad.

## `sources/bpf-next/arch/arm64/include/asm/lse.h`
- Purpose: helper glue for choosing between LL/SC and LSE atomics plus runtime instruction patching support.
- Key symbols/config: `__LSE_PREAMBLE`, `__lse_ll_sc_body(op, ...)`, and `ARM64_LSE_ATOMIC_INSN(llsc, lse)` which wraps `ALTERNATIVE(..., ARM64_HAS_LSE_ATOMICS)`.
- Integration/risk/study: depends on atomic backends, alternative patching, and CPU caps; the design centralizes dual-path atomic selection, so correctness depends on operation pairs being semantically identical.

## `sources/bpf-next/arch/arm64/include/asm/lsui.h`
- Purpose: analogous helper layer for LSUI-enabled atomics/operations when configured.
- Key symbols/config: `__LSUI_PREAMBLE`; `__lsui_llsc_body()` selects `__lsui_*` vs `__llsc_*` only when `CONFIG_ARM64_LSUI` and `ARM64_HAS_LSUI` are active.
- Integration/risk/study: depends on alternative patching and CPU caps; the main point is that LSUI support is optional at both build and runtime.

## `sources/bpf-next/arch/arm64/include/asm/mem_encrypt.h`
- Purpose: arm64 memory-encryption interface, currently framed around Arm CCA Realm behavior and DMA address translation.
- Key symbols/config: `struct arm64_mem_crypt_ops`, registration via `arm64_mem_crypt_ops_register()`, page-state helpers `set_memory_{encrypted,decrypted}()`, `force_dma_unencrypted()` using `is_realm_world()`, and DMA address transforms via `PROT_NS_SHARED`.
- Integration/risk/study: depends on `rsi.h`; this is an arch hook layer, and the main study point is that “encrypted” DMA buffers are represented by non-canonical/shared IPA manipulation rather than a separate software address space.

## `sources/bpf-next/arch/arm64/include/asm/memory.h`
- Purpose: core arm64 virtual/physical memory layout and translation header, defining kernel VA regions, KASAN shadowing, stack sizing, memory attributes, and virt/phys/page conversions.
- Key symbols/config: major layout constants like `PAGE_OFFSET`, `PAGE_END`, `KIMAGE_VADDR`, `MODULES_VADDR`, `VMEMMAP_*`, `SEGMENT_ALIGN`, attribute indices `MT_*`, tag helpers, `virt_to_phys()/phys_to_virt()`, `page_to_virt()/virt_to_page()`, and `virt_addr_valid()`.
- Integration/risk/study: depends on `page-def.h` and later pulls in `boot.h`, `sections.h`, `sysreg.h`; this file encodes the arm64 kernel address-space contract, so nearly every memory-management consumer depends on its exact arithmetic.

## `sources/bpf-next/arch/arm64/include/asm/mman.h`
- Purpose: arch hooks for mmap/mprotect validation and translation of userspace `prot`/mapping flags into arm64 VM flags.
- Key symbols/config: `arch_calc_vm_prot_bits()` enables BTI/MTE/POE-related bits, `arch_calc_vm_flag_bits()` restricts `VM_MTE_ALLOWED` mostly to anonymous/shmem/hugetlb mappings, `arch_validate_prot()` checks supported `PROT_*`, and `arch_validate_flags()` rejects invalid MTE/GCS combinations.
- Integration/risk/study: depends on VFS, hugetlb, shmem, and runtime feature probes; risks are mostly policy regressions when new userspace protection features are added.

## `sources/bpf-next/arch/arm64/include/asm/mmu.h`
- Purpose: arm64 MMU context type and a small set of boot/MM declarations related to ASIDs, KPTI, and page-table setup.
- Key symbols/config: `mm_context_t`, `USER_ASID_BIT/FLAG`, `ASID(mm)`, boot functions like `paging_init()` and `create_pgd_mapping()`, `kaslr_requires_kpti()`, and `page_alloc_available`.
- Integration/risk/study: depends on cpufeature and low-level MM init code; the ASID rollover comment is important because it explains the concurrency contract relied on by TLB invalidation paths.

## `sources/bpf-next/arch/arm64/include/asm/mmu_context.h`
- Purpose: arm64 process address-space switch logic: TTBR0 management, idmap install/uninstall, ASID/context switching, saved PAN TTBR state, and pkey-related helpers.
- Key symbols/config: `cpu_set_reserved_ttbr0*()`, `cpu_{install,uninstall}_idmap()`, `cpu_install_ttbr0()`, `switch_mm()`, `init_new_context()`, `update_saved_ttbr0()`, `arch_vma_access_permitted()`, and `mm_untag_mask()`.
- Integration/risk/study: depends on scheduler, pgtable, TLB, GCS, pkeys, and cpufeatures; this is highly ordering-sensitive code where barriers/ISBs and reserved page tables prevent speculative or stale-TLB hazards.

## `sources/bpf-next/arch/arm64/include/asm/module.h`
- Purpose: arm64 module-loader support for PLT/veneer generation and arch-specific module bookkeeping.
- Key symbols/config: `struct mod_plt_sec`, `struct mod_arch_specific`, `struct plt_entry`, emitters `module_emit_plt_entry()` / `module_emit_veneer_for_adrp()`, `is_forbidden_offset_for_adrp()`, and `find_section()`.
- Integration/risk/study: depends on ELF/module infrastructure and CPU errata caps; the ADPR erratum workaround and PLT entry layout are ABI/tooling-relevant for relocatable module code generation.

## `sources/bpf-next/arch/arm64/include/asm/module.lds.h`
- Purpose: extra linker-script fragments for arm64 modules.
- Key symbols/config: forces placeholder sections for `.plt`, `.init.plt`, ftrace trampolines, merges `.text.hot` under `CONFIG_KASAN_SW_TAGS`, and moves `.eh_frame` into `.init` when `CONFIG_UNWIND_TABLES`.
- Integration/risk/study: purely build/linker-facing; it prevents duplicate-section warnings and shapes module image layout seen by the loader.

## `sources/bpf-next/arch/arm64/include/asm/mpam.h`
- Purpose: arm64 MPAM context-switch support and per-CPU/task default/current state management.
- Key symbols/config: static key `mpam_enabled`, per-CPU `arm64_mpam_{default,current}`, global default `arm64_mpam_global_default`, register composition helper `__mpam_regval()`, and `mpam_thread_switch()` which writes `MPAM1_EL1`, optional `MPAMSM_EL1`, then `MPAM0_EL1`.
- Integration/risk/study: depends on `arm_mpam.h`, `jump_label`, `percpu`, `sched.h`, and `sysreg.h`; the comment about racing resctrl updates is the main correctness note because mixed PARTID/PMG pairs would mis-attribute cache/resource partitions.

## `sources/bpf-next/arch/arm64/include/asm/mshyperv.h`
- Purpose: arm64-specific Hyper-V guest hooks for VP register access via SMCCC hypercalls.
- Key symbols/config: declares `hv_{get,set}_vpreg*()`, aliases them to MSR-style helpers, explicitly says nested Hyper-V is unsupported on arm64, and defines the vendor-hypervisor SMCCC function ID `HV_FUNC_ID`.
- Integration/risk/study: depends on `arm-smccc.h` and Hyper-V headers; this is a narrow interop layer where ABI correctness matters more than complexity.

## `sources/bpf-next/arch/arm64/include/asm/mte-def.h`
- Purpose: common MTE constants and assembly preamble.
- Key symbols/config: `MTE_GRANULE_SIZE`, `MTE_TAG_SHIFT`, `MTE_TAG_MASK`, `MTE_PAGE_TAG_STORAGE`, and `__MTE_PREAMBLE`.
- Integration/risk/study: low-level constants reused by MTE/KASAN/MTE assembly; binary correctness depends on these matching the architectural MTE encoding.

## `sources/bpf-next/arch/arm64/include/asm/mte-kasan.h`
- Purpose: MTE operations needed by KASAN HW tags mode, including TCO control, tag reads/writes, random-tag generation, and bulk tag initialization.
- Key symbols/config: async-mode static key `mte_async_or_asymm_mode`, `mte_{enable,disable}_tco()`, `mte_get_{ptr,mem,random}_tag()`, `mte_set_mem_tag_range()`, and kernel mode selectors like `mte_enable_kernel_{sync,async,asymm}`.
- Integration/risk/study: depends on `mte-def.h`, cpufeatures, and optional `CONFIG_KASAN_HW_TAGS`; `mte_set_mem_tag_range()` is performance-sensitive and uses DC GVA/GZVA block sizing, so it is a good study target.

## `sources/bpf-next/arch/arm64/include/asm/mte.h`
- Purpose: full arm64 MTE kernel interface for tag save/restore, page/folio tag bookkeeping, task switch hooks, userspace controls, and async fault checks.
- Key symbols/config: page flags `PG_mte_tagged`/`PG_mte_lock`, tagging helpers `set_page_mte_tagged()`, `try_page_mte_tagging()`, hugetlb equivalents, lifecycle hooks `mte_thread_switch()`, userspace controls `set_mte_ctrl()/get_mte_ctrl()`, and TFSR check helpers for async/asymmetric fault modes.
- Integration/risk/study: depends on page flags, task state, pgtable types, and optional KASAN; ordering barriers around tag visibility are the key subtlety.

## `sources/bpf-next/arch/arm64/include/asm/neon-intrinsics.h`
- Purpose: makes ARM NEON intrinsics usable in kernel code despite kernel-specific integer typedefs and tool quirks.
- Key symbols/config: redefines `__INT64_TYPE__` / `__UINT64_TYPE__` so `stdint`-derived Neon types match kernel `u64/s64`, skips `<arm_neon.h>` under `__GENKSYMS__`, and suppresses a clang pointer-type warning.
- Integration/risk/study: build/toolchain-facing rather than runtime logic; intended to keep NEON intrinsics compatible with kernel type conventions and symbol generation.

## `sources/bpf-next/arch/arm64/include/asm/neon.h`
- Purpose: public kernel NEON usage API.
- Key symbols/config: `cpu_has_neon()` maps to `system_supports_fpsimd()`, and callers use `kernel_neon_begin()/kernel_neon_end()` to borrow FP/SIMD state.
- Integration/risk/study: depends on `fpsimd.h`; runtime correctness depends on surrounding FP ownership/scheduling logic, not this header itself.

## `sources/bpf-next/arch/arm64/include/asm/numa.h`
- Purpose: trivial arm64 NUMA wrapper.
- Key symbols/config: only includes `topology.h` and `asm-generic/numa.h`.
- Integration/risk/study: no arm64-specific policy here; it mainly exists for include-path consistency.

## `sources/bpf-next/arch/arm64/include/asm/page-def.h`
- Purpose: minimal page-definition wrapper.
- Key symbols/config: only includes `linux/const.h` and `vdso/page.h`.
- Integration/risk/study: mostly an include boundary so page constants can be shared cleanly.

## `sources/bpf-next/arch/arm64/include/asm/page.h`
- Purpose: arm64 page-copy/clear APIs and page/folio-related helpers layered on top of `memory.h`.
- Key symbols/config: declares `copy_page()`, `clear_page()`, highpage helpers, `vma_alloc_zeroed_movable_folio()`, `tag_clear_highpages()`, `pgtable_t`, `pfn_is_map_memory()`, and `VMA_DATA_DEFAULT_FLAGS` with optional `VMA_MTE_ALLOWED_BIT`.
- Integration/risk/study: depends on `pgtable-types.h` then `memory.h`; study here is mostly about which helpers are arch-overridden and how MTE affects default VMA data flags.

## `sources/bpf-next/arch/arm64/include/asm/paravirt.h`
- Purpose: tiny arm64 paravirt hook declaration.
- Key symbols/config: declares `pv_time_init()` under `CONFIG_PARAVIRT`, otherwise a no-op macro.
- Integration/risk/study: simple build-time feature hook.

## `sources/bpf-next/arch/arm64/include/asm/pci.h`
- Purpose: arm64 PCI arch wrapper.
- Key symbols/config: sets `PCIBIOS_MIN_IO` to `0x1000`, `pcibios_assign_all_busses()` follows `PCI_REASSIGN_ALL_BUS`, and `arch_can_pci_mmap_wc()` returns 1.
- Integration/risk/study: depends on DMA and IO headers plus generic PCI; mostly policy constants, little logic.

## `sources/bpf-next/arch/arm64/include/asm/percpu.h`
- Purpose: arm64 per-CPU access implementation, including TPIDR-based offset selection and arch-specific read/write/add/or/and/xchg/cmpxchg helpers.
- Key symbols/config: `set_my_cpu_offset()`, `__{hyp,kern}_my_cpu_offset()`, many generated `__percpu_*` primitives built on LL/SC or LSE, protected `this_cpu_*` wrappers, and nVHE overrides for `per_cpu_offset` and raw access under `CONFIG_DEBUG_PREEMPT`.
- Integration/risk/study: depends on alternative patching, cmpxchg, sysregs, preemption, and `lse.h`; this is performance- and correctness-critical infrastructure, especially around preemption disabling and VHE/nVHE TPIDR selection.

## `sources/bpf-next/arch/arm64/include/asm/perf_event.h`
- Purpose: arm64 perf helper definitions.
- Key symbols/config: `perf_arch_bpf_user_pt_regs(regs)` exposes `user_regs`, and `perf_arch_fetch_caller_regs()` seeds a pt_regs-like snapshot with PC, FP, SP, and `PSR_MODE_EL1h`.
- Integration/risk/study: tiny interface layer between perf/BPF and arm64 register format.

## `sources/bpf-next/arch/arm64/include/asm/pgalloc.h`
- Purpose: arm64 page-table allocation/population helpers for each level.
- Key symbols/config: `__{pud,p4d,pgd,pmd}_populate()` and public `pud_populate()`, `p4d_populate()`, `pgd_populate()`, `pmd_populate*_kernel()` select AF/PXN/UXN bits depending on whether the target is `init_mm` or a userspace MM.
- Integration/risk/study: depends on `pgtable-hwdef.h`, processor/cache/TLB headers, and generic pgalloc; key detail is how kernel vs user tables differ in execute-never bits at intermediate levels.

## `sources/bpf-next/arch/arm64/include/asm/pgtable-hwdef.h`
- Purpose: raw hardware page-table geometry and descriptor-bit definitions for arm64.
- Key symbols/config: `PTDESC_TABLE_SHIFT`, `ARM64_HW_PGTABLE_LEVELS()`, `ARM64_HW_PGTABLE_LEVEL_SHIFT()`, all `{PMD,PUD,P4D,PGDIR}_SHIFT/SIZE/MASK`, contiguous mapping sizes, descriptor bitfields for all levels, PTE attribute encodings, and TCR/TTBR masks.
- Integration/risk/study: depends on `memory.h`; this is foundational arithmetic and bit layout used by most MM/KVM code, and mistakes here would propagate everywhere.

## `sources/bpf-next/arch/arm64/include/asm/mte.h`
- Purpose: full arm64 MTE kernel interface for tag save/restore, page/folio tag bookkeeping, task switch hooks, userspace controls, and async fault checks.
- Key symbols/config: page flags `PG_mte_tagged`/`PG_mte_lock`, tagging helpers `set_page_mte_tagged()`, `try_page_mte_tagging()`, hugetlb equivalents, lifecycle hooks `mte_thread_switch()`, userspace controls `set_mte_ctrl()/get_mte_ctrl()`, and TFSR check helpers for async/asymmetric fault modes.
- Integration/risk/study: depends on page flags, task state, pgtable types, and optional KASAN; ordering barriers around tag visibility are the key subtlety.

## `sources/bpf-next/arch/arm64/include/asm/module.h`
- Purpose: arm64 module-loader support for PLT/veneer generation and arch-specific module bookkeeping.
- Key symbols/config: `struct mod_plt_sec`, `struct mod_arch_specific`, `struct plt_entry`, emitters `module_emit_plt_entry()` / `module_emit_veneer_for_adrp()`, `is_forbidden_offset_for_adrp()`, and `find_section()`.
- Integration/risk/study: depends on ELF/module infrastructure and CPU errata caps; the ADPR erratum workaround and PLT entry layout are ABI/tooling-relevant for relocatable module code generation.

## `sources/bpf-next/arch/arm64/include/asm/mpam.h`
- Purpose: arm64 MPAM context-switch support and per-CPU/task default/current state management.
- Key symbols/config: static key `mpam_enabled`, per-CPU `arm64_mpam_{default,current}`, global default `arm64_mpam_global_default`, register composition helper `__mpam_regval()`, and `mpam_thread_switch()` which writes `MPAM1_EL1`, optional `MPAMSM_EL1`, then `MPAM0_EL1`.
- Integration/risk/study: depends on `arm_mpam.h`, `jump_label`, `percpu`, `sched.h`, and `sysreg.h`; the comment about racing resctrl updates is the main correctness note because mixed PARTID/PMG pairs would mis-attribute cache/resource partitions.

## `sources/bpf-next/arch/arm64/include/asm/mshyperv.h`
- Purpose: arm64-specific Hyper-V guest hooks for VP register access via SMCCC hypercalls.
- Key symbols/config: declares `hv_{get,set}_vpreg*()`, aliases them to MSR-style helpers, explicitly says nested Hyper-V is unsupported on arm64, and defines the vendor-hypervisor SMCCC function ID `HV_FUNC_ID`.
- Integration/risk/study: depends on `arm-smccc.h` and Hyper-V headers; this is a narrow interop layer where ABI correctness matters more than complexity.

## `sources/bpf-next/arch/arm64/include/asm/mte-def.h`
- Purpose: common MTE constants and assembly preamble.
- Key symbols/config: `MTE_GRANULE_SIZE`, `MTE_TAG_SHIFT`, `MTE_TAG_MASK`, `MTE_PAGE_TAG_STORAGE`, and `__MTE_PREAMBLE`.
- Integration/risk/study: low-level constants reused by MTE/KASAN/MTE assembly; binary correctness depends on these matching the architectural MTE encoding.

## `sources/bpf-next/arch/arm64/include/asm/mte-kasan.h`
- Purpose: MTE operations needed by KASAN HW tags mode, including TCO control, tag reads/writes, random-tag generation, and bulk tag initialization.
- Key symbols/config: async-mode static key `mte_async_or_asymm_mode`, `mte_{enable,disable}_tco()`, `mte_get_{ptr,mem,random}_tag()`, `mte_set_mem_tag_range()`, and kernel mode selectors like `mte_enable_kernel_{sync,async,asymm}`.
- Integration/risk/study: depends on `mte-def.h`, cpufeatures, and optional `CONFIG_KASAN_HW_TAGS`; `mte_set_mem_tag_range()` is performance-sensitive and uses DC GVA/GZVA block sizing, so it is a good study target.

## `sources/bpf-next/arch/arm64/include/asm/mte.h`
- Purpose: full arm64 MTE kernel interface for tag save/restore, page/folio tag bookkeeping, task switch hooks, userspace controls, and async fault checks.
- Key symbols/config: page flags `PG_mte_tagged`/`PG_mte_lock`, tagging helpers `set_page_mte_tagged()`, `try_page_mte_tagging()`, hugetlb equivalents, lifecycle hooks `mte_thread_switch()`, userspace controls `set_mte_ctrl()/get_mte_ctrl()`, and TFSR check helpers for async/asymmetric fault modes.
- Integration/risk/study: depends on page flags, task state, pgtable types, and optional KASAN; ordering barriers around tag visibility are the key subtlety.

## `sources/bpf-next/arch/arm64/include/asm/neon-intrinsics.h`
- Purpose: makes ARM NEON intrinsics usable in kernel code despite kernel-specific integer typedefs and tool quirks.
- Key symbols/config: redefines `__INT64_TYPE__` / `__UINT64_TYPE__` so `stdint`-derived Neon types match kernel `u64/s64`, skips `<arm_neon.h>` under `__GENKSYMS__`, and suppresses a clang pointer-type warning.
- Integration/risk/study: build/toolchain-facing rather than runtime logic; intended to keep NEON intrinsics compatible with kernel type conventions and symbol generation.

## `sources/bpf-next/arch/arm64/include/asm/neon.h`
- Purpose: public kernel NEON usage API.
- Key symbols/config: `cpu_has_neon()` maps to `system_supports_fpsimd()`, and callers use `kernel_neon_begin()/kernel_neon_end()` to borrow FP/SIMD state.
- Integration/risk/study: depends on `fpsimd.h`; runtime correctness depends on surrounding FP ownership/scheduling logic, not this header itself.

## `sources/bpf-next/arch/arm64/include/asm/numa.h`
- Purpose: trivial arm64 NUMA wrapper.
- Key symbols/config: only includes `topology.h` and `asm-generic/numa.h`.
- Integration/risk/study: no arm64-specific policy here; it mainly exists for include-path consistency.

## `sources/bpf-next/arch/arm64/include/asm/page-def.h`
- Purpose: minimal page-definition wrapper.
- Key symbols/config: only includes `linux/const.h` and `vdso/page.h`.
- Integration/risk/study: mostly an include boundary so page constants can be shared cleanly.

## `sources/bpf-next/arch/arm64/include/asm/page.h`
- Purpose: arm64 page-copy/clear APIs and page/folio-related helpers layered on top of `memory.h`.
- Key symbols/config: declares `copy_page()`, `clear_page()`, highpage helpers, `vma_alloc_zeroed_movable_folio()`, `tag_clear_highpages()`, `pgtable_t`, `pfn_is_map_memory()`, and `VMA_DATA_DEFAULT_FLAGS` with optional `VMA_MTE_ALLOWED_BIT`.
- Integration/risk/study: depends on `pgtable-types.h` then `memory.h`; study here is mostly about which helpers are arch-overridden and how MTE affects default VMA data flags.

## `sources/bpf-next/arch/arm64/include/asm/paravirt.h`
- Purpose: tiny arm64 paravirt hook declaration.
- Key symbols/config: declares `pv_time_init()` under `CONFIG_PARAVIRT`, otherwise a no-op macro.
- Integration/risk/study: simple build-time feature hook.

## `sources/bpf-next/arch/arm64/include/asm/pci.h`
- Purpose: arm64 PCI arch wrapper.
- Key symbols/config: sets `PCIBIOS_MIN_IO` to `0x1000`, `pcibios_assign_all_busses()` follows `PCI_REASSIGN_ALL_BUS`, and `arch_can_pci_mmap_wc()` returns 1.
- Integration/risk/study: depends on DMA and IO headers plus generic PCI; mostly policy constants, little logic.

## `sources/bpf-next/arch/arm64/include/asm/percpu.h`
- Purpose: arm64 per-CPU access implementation, including TPIDR-based offset selection and arch-specific read/write/add/or/and/xchg/cmpxchg helpers.
- Key symbols/config: `set_my_cpu_offset()`, `__{hyp,kern}_my_cpu_offset()`, many generated `__percpu_*` primitives built on LL/SC or LSE, protected `this_cpu_*` wrappers, and nVHE overrides for `per_cpu_offset` and raw access under `CONFIG_DEBUG_PREEMPT`.
- Integration/risk/study: depends on alternative patching, cmpxchg, sysregs, preemption, and `lse.h`; this is performance- and correctness-critical infrastructure, especially around preemption disabling and VHE/nVHE TPIDR selection.

## `sources/bpf-next/arch/arm64/include/asm/perf_event.h`
- Purpose: arm64 perf helper definitions.
- Key symbols/config: `perf_arch_bpf_user_pt_regs(regs)` exposes `user_regs`, and `perf_arch_fetch_caller_regs()` seeds a pt_regs-like snapshot with PC, FP, SP, and `PSR_MODE_EL1h`.
- Integration/risk/study: tiny interface layer between perf/BPF and arm64 register format.

## `sources/bpf-next/arch/arm64/include/asm/pgalloc.h`
- Purpose: arm64 page-table allocation/population helpers for each level.
- Key symbols/config: `__{pud,p4d,pgd,pmd}_populate()` and public `pud_populate()`, `p4d_populate()`, `pgd_populate()`, `pmd_populate*_kernel()` select AF/PXN/UXN bits depending on whether the target is `init_mm` or a userspace MM.
- Integration/risk/study: depends on `pgtable-hwdef.h`, processor/cache/TLB headers, and generic pgalloc; key detail is how kernel vs user tables differ in execute-never bits at intermediate levels.

## `sources/bpf-next/arch/arm64/include/asm/pgtable-hwdef.h`
- Purpose: raw hardware page-table geometry and descriptor-bit definitions for arm64.
- Key symbols/config: `PTDESC_TABLE_SHIFT`, `ARM64_HW_PGTABLE_LEVELS()`, `ARM64_HW_PGTABLE_LEVEL_SHIFT()`, all `{PMD,PUD,P4D,PGDIR}_SHIFT/SIZE/MASK`, contiguous mapping sizes, descriptor bitfields for all levels, PTE attribute encodings, and TCR/TTBR masks.
- Integration/risk/study: depends on `memory.h`; this is foundational arithmetic and bit layout used by most MM/KVM code, and mistakes here would propagate everywhere.
