## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/ffa.c`
- Purpose: EL2 FF-A proxy for host SMC calls, mainly to stop unsafe host sharing/lending of guest-owned memory while still forwarding supported FF-A traffic to EL3/SPMD.
- Important symbols/config: `kvm_host_ffa_handler()` is the trap entry; `hyp_ffa_init()` allocates proxy TX/RX/descriptor storage; `do_ffa_rxtx_map()`, `do_ffa_mem_xfer()`, `do_ffa_mem_frag_tx()`, `do_ffa_mem_reclaim()`, and `do_ffa_version()` implement the stateful paths; global state is `hyp_buffers`, `host_buffers`, `ffa_desc_buf`, `hyp_ffa_version`, `has_version_negotiated`, `version_lock`.
- Dependencies/integration: relies on SMCCC wrappers (`hyp_smccc_1_2_smc`), FF-A ABI structs/helpers, and pKVM memory ownership helpers such as `__pkvm_host_share_hyp()`, `__pkvm_host_share_ffa()`, `hyp_pin_shared_mem()`. Integrated from `handle_host_smc()` through `kvm_host_ffa_handler()`.
- Risks/study notes: correctness depends on serialized RX/TX buffer use under `host_buffers.lock`; rollback is partial for fragment failures and comments explicitly note pages can get stuck shared; several paths trust SPMD responses enough to continue after minimal validation; version negotiation is one-time global state, so study how it interacts with mixed FF-A clients and firmware quirks.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/gen-hyprel.c`
- Purpose: host-side build utility that scans relocatable hyp ELF objects and emits linker-assembled relocation metadata used later to rewrite kernel VAs into hyp VAs.
- Important symbols/config: global `elf` holds mapped ELF state; `init_elf()` validates ELF64/AArch64/endianness/`ET_REL`; `emit_rela_abs64()` emits `.word` plus `.reloc ... R_AARCH64_PREL32`; only hyp sections (`.hyp*`) are processed via `emit_rela_section()`.
- Dependencies/integration: depends on ELF layout, `generated/autoconf.h` endianness config, and linker script conventions such as section prefix `.hyp` and symbol prefix `__hyp_section_`. Output becomes an assembly source for `vmlinux` linking.
- Risks/study notes: only a curated relocation allowlist is accepted; unexpected `SHT_REL` or unknown AArch64 relocation types hard-fail the build. Study this together with the hyp linker script and runtime VA fixup consumer.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/host.S`
- Purpose: low-level EL2 host entry/exit path, host exception vectors, panic path, and raw SMC forwarding glue.
- Important symbols/config: `__host_exit` saves host GPRs and calls `handle_trap`; `__host_enter` restores and `eret`s; `__hyp_do_panic` prepares return to host panic handler; `__kvm_hyp_host_vector` defines host EL2 vectors; `__kvm_hyp_host_forward_smc` marshals `x0`-`x17` through `smc #0`. Pointer-auth save/restore is conditional on `CONFIG_ARM64_PTR_AUTH_KERNEL` and `ARM64_KVM_PROTECTED_MODE`.
- Dependencies/integration: uses `kvm_cpu_context` layout macros, ptrauth helpers, host vector symbol from init, and the C trap handler in `hyp-main.c`.
- Risks/study notes: register preservation is ABI-critical; vector slots must stay within 0x80 bytes; panic behavior depends on whether host context was fully saved. Read with `switch.c` and `hyp-main.c` to follow trap-to-return control flow.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp-init.S`
- Purpose: EL2 bootstrap and CPU bring-up/resume assembly, including initial HVC dispatcher, EL2 state setup, MMU enablement, vector installation, and stub-HVC reset flows.
- Important symbols/config: `__kvm_hyp_init` is the idmap vector table entry; `___kvm_hyp_init` programs `MAIR_EL2`, `HCR_EL2`, `VTTBR_EL2`, `VTCR_EL2`, `TTBR0_EL2`, `TCR_EL2`, `SCTLR_EL2`, and `VBAR_EL2`; `kvm_hyp_cpu_entry`/`kvm_hyp_cpu_resume` are PSCI targets; `__pkvm_init_switch_pgd` switches EL2 page tables and stack.
- Dependencies/integration: consumes `struct kvm_nvhe_init_params` offsets, calls C/asm helpers like `__kvm_init_el2_state`, `reset`, and is targeted by PSCI relay code.
- Risks/study notes: this is sensitive to boot EL, `E2H` replay, alternative patching, and BTI/ptrauth features. The stub-HVC paths are ABI/tooling relevant because they keep a minimal callable EL2 interface before full hyp init.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp-main.c`
- Purpose: main host-trap dispatcher and host hypercall router inside nVHE, plus host/guest vCPU state synchronization for pKVM and tracing hooks.
- Important symbols/config: many `handle___...` functions implement host HVC services; `host_hcall[]` maps SMCCC IDs to handlers; `handle_host_hcall()` gates early vs post-init pKVM calls; `handle_host_smc()` routes PSCI, FF-A, or raw SMC passthrough; `handle_trap()` dispatches by ESR class.
- Dependencies/integration: ties together `mem_protect.c`, `pkvm.c`, TLB helpers, VGIC helpers, tracing, timer, `kvm_host_psci_handler()`, and `kvm_host_ffa_handler()`. Assembly entry `__host_exit` lands here.
- Risks/study notes: the host hypercall ABI is table-driven and must stay aligned with SMCCC ID definitions; many handlers trust host pointers only after `kern_hyp_va()`/pinning or pKVM checks; MTE sysreg handling explicitly synthesizes UNDEF for trapped host accesses.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp-smp.c`
- Purpose: minimal hyp-side copies of SMP/per-CPU topology data.
- Important symbols/config: `hyp_cpu_logical_map[]` caches boot-time online CPU MPIDRs; `cpu_logical_map()` validates index; `kvm_arm_hyp_percpu_base[]` and `__hyp_per_cpu_offset()` compute hyp percpu offsets from host-provided bases and `__per_cpu_start`.
- Dependencies/integration: used by PSCI relay and general percpu access logic.
- Risks/study notes: CPUs not online at KVM init are intentionally unsupported; bad `percpu_base` or logical map population would break secondary CPU bring-up and percpu address translation.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp.lds.S`
- Purpose: partial-link linker script for nVHE EL2 objects.
- Important symbols/config: lays out `.hyp.idmap.text`, `.hyp.text`, `.hyp.data..ro_after_init`, `.hyp.rodata`, optional `.hyp.event_ids`, aligned `.hyp.data..percpu`, `.hyp.bss`, `.hyp.data`; `PERCPU_INPUT(L1_CACHE_BYTES)` preserves percpu packing.
- Dependencies/integration: relies on `HYP_SECTION`/`BEGIN_HYP_SECTION` macros from hyp image headers and on consumers like `gen-hyprel.c` expecting `.hyp*` section naming.
- Risks/study notes: alignment of `.data..percpu` and event sections is ABI-relevant for runtime mapping and tracing; changes here affect relocation generation, symbol naming, and memory accounting in setup.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/list_debug.c`
- Purpose: nVHE-local list corruption checks mirroring `lib/list_debug.c` without pulling in the full kernel implementation.
- Important symbols/config: `NVHE_CHECK_DATA_CORRUPTION()` wraps `BUG()` or `WARN_ON(1)` depending on `CONFIG_BUG_ON_DATA_CORRUPTION`; exported slowpaths are `__list_add_valid_or_report()` and `__list_del_entry_valid_or_report()`.
- Dependencies/integration: depends on `struct list_head`, poison values, and is used implicitly by list debug instrumentation in hyp code paths.
- Risks/study notes: this is purely diagnostic and intentionally simple; a corruption hit in hyp is severe because it may crash EL2.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/mem_protect.c`
- Purpose: core pKVM ownership/state machine for host, hyp, and guest pages plus host stage-2 management and host-fault handling.
- Important symbols/config: global `host_mmu`, `host_s2_pool`, `current_vm`; lock helpers `host_lock_component()`, `guest_lock_component()`, `hyp_lock_component()`; host/guest stage-2 init via `kvm_host_prepare_stage2()` and `kvm_guest_prepare_stage2()`; ownership APIs such as `__pkvm_host_share_hyp()`, `__pkvm_host_donate_guest()`, `__pkvm_host_share_guest()`, `__pkvm_guest_share_host()`, `__pkvm_host_force_reclaim_page_guest()`; debug selftest behind `CONFIG_NVHE_EL2_DEBUG`.
- Dependencies/integration: built on `kvm_pgtable`, hyp page metadata, memblock inventory, fixmap helpers, VM table lookup, and trap reinjection (`inject_host_exception`). It is the main enforcement layer behind FF-A proxying, donated-memory setup, guest sharing, and host abort repair.
- Risks/study notes: lock ordering matters (`host` then `hyp`/`guest`); invalid-PTE annotations encode ownership metadata, so bitfield changes are ABI-sensitive; `host_stage2_force_pte_cb()` exists to avoid losing ownership state via block mapping collapse; selftest documents the intended state transitions and is worth reading first.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/mm.c`
- Purpose: manages hyp stage-1 mappings, private VA allocation, vmemmap backing, fixmap/fixblock machinery, vector mapping, stack mapping, and memcache refill.
- Important symbols/config: global `pkvm_pgtable`, `pkvm_pgd_lock`, `hyp_memory[]`, `hyp_memblock_nr`, `__hyp_vmemmap`, `__io_map_base`; mapping helpers `pkvm_create_mappings*()`, `__pkvm_create_private_mapping()`; fixmap APIs `hyp_fixmap_map()/unmap()` and `hyp_fixblock_map()/unmap()`; `hyp_create_idmap()` splits VA space for idmap/IO/vmemmap.
- Dependencies/integration: used by setup, mem protection, FF-A proxy pinning, stacktrace overflow stack access, and tracing backing admission. Uses `kvm_pgtable_hyp_map`, page allocator, and host donation helpers.
- Risks/study notes: fixmap correctness depends on explicit break-before-make style invalidation; private VA allocation is monotonic; `create_fixblock()` is only present for smaller page sizes and affects performance of guest page cache maintenance.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/page_alloc.c`
- Purpose: buddy-style page allocator for hyp memory pools using `struct hyp_page` metadata stored in hyp vmemmap.
- Important symbols/config: `hyp_alloc_pages()`, `hyp_put_page()`, `hyp_get_page()`, `hyp_split_page()`, `hyp_pool_init()`; internal helpers manage buddy lookup/coalescing and reuse page contents as list nodes.
- Dependencies/integration: used by stage-1 and stage-2 page-table allocators, memcache refill, setup, and VM teardown. Assumes `hyp_page` metadata and `hyp_virt_to_page()`/`hyp_page_to_virt()` are valid.
- Risks/study notes: free-list node storage inside freed pages means pages must be zeroed on attach/extract; refcount changes and buddy tree edits are lock-coupled; external pages can be inserted without coalescing if outside pool range.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/pkvm.c`
- Purpose: pKVM VM/vCPU lifecycle, handle table, protected-VM feature sanitization, donated metadata memory management, teardown, and protected guest HVC services.
- Important symbols/config: global `loaded_hyp_vcpu`, `vm_table`, `vm_table_lock`, `HANDLE_OFFSET`; lifecycle APIs `__pkvm_reserve_vm()`, `__pkvm_init_vm()`, `__pkvm_init_vcpu()`, `__pkvm_start_teardown_vm()`, `__pkvm_finalize_teardown_vm()`; feature init in `pkvm_init_features_from_host()`, `pkvm_vcpu_init_traps()`, `kvm_init_pvm_id_regs()`; guest paravirt HVC handler `kvm_handle_pvm_hvc64()`.
- Dependencies/integration: depends on memory ownership helpers, VM table locking, host pinned `struct kvm`/`struct kvm_vcpu`, SVE pinning, and guest run path in `switch.c`.
- Risks/study notes: publication ordering uses `smp_store_release()`/`smp_load_acquire()` for vCPU slots; handle-table entries can be `RESERVED_ENTRY` before full init; teardown requires zero refcount on the hyp VM object; protected guest memshare/unshare HVCs are tightly coupled to ownership transitions in `mem_protect.c`.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/psci-relay.c`
- Purpose: intercepts host PSCI SMC calls, forwards safe ones to firmware, and rewrites CPU_ON/SUSPEND flows so resumed CPUs re-enter EL2/hyp before returning to the host.
- Important symbols/config: `kvm_host_psci_config` carries host-advertised PSCI version and IDs; per-CPU `cpu_on_args`/`suspend_args` store boot targets; `psci_cpu_on()`, `psci_cpu_suspend()`, `psci_system_suspend()` program entry through `kvm_hyp_cpu_entry`/`kvm_hyp_cpu_resume`; `kvm_host_psci_handler()` is the trap hook.
- Dependencies/integration: uses `cpu_logical_map()` from `hyp-smp.c`, percpu init params, SMCCC wrappers, and host re-entry assembly `__host_enter`.
- Risks/study notes: only CPUs online at KVM init can be booted; lockless suspend args rely on self-suspend semantics; PSCI ABI handling varies across 0.1/0.2/1.x and is partly data-driven from `kvm_host_psci_config`.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/setup.c`
- Purpose: orchestrates pKVM bootstrap after early EL2 entry by dividing reserved memory, rebuilding mappings, initializing allocators/page tables, fixing ownership metadata, enabling FF-A proxying, and publishing the VM table.
- Important symbols/config: memory slices `vmemmap_base`, `vm_table_base`, `hyp_pgt_base`, `host_s2_pgt_base`, `selftest_base`, `ffa_proxy_pages`; `divide_memory_pool()`, `recreate_hyp_mappings()`, `fix_host_ownership()`, `fix_hyp_pgtable_refcnt()`, `__pkvm_init_finalise()`, `__pkvm_init()`.
- Dependencies/integration: consumes early allocator, `mm.c`, `mem_protect.c`, `pkvm.c`, FF-A init, and per-CPU `kvm_init_params`. `__pkvm_init()` ends by calling idmapped `__pkvm_init_switch_pgd`.
- Risks/study notes: ordering is critical: vmemmap must be backed before installing the real allocator, host stage-2 must exist before fixing ownership, and host return from `__pkvm_init_finalise()` is non-returning. This file is the best high-level roadmap of pKVM bring-up.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/stacktrace.c`
- Purpose: captures enough stack state for host-side backtraces after hyp panic, with different handling for non-protected nVHE and protected pKVM.
- Important symbols/config: per-CPU `overflow_stack`, `kvm_stacktrace_info`, and optional `pkvm_stacktrace`; `hyp_prepare_backtrace()` stores FP/PC and stack bounds; `pkvm_save_backtrace()` unwinds into a shared buffer when `CONFIG_PKVM_STACKTRACE` is enabled; public entry is `kvm_nvhe_prepare_backtrace()`.
- Dependencies/integration: panic path in `switch.c` calls this; protected unwinding uses `asm/stacktrace/nvhe.h` helpers and per-CPU stack layout from init params.
- Risks/study notes: protected mode exposes a bounded PC list instead of raw stack pointers; unwind quality depends on valid frame records and shared stack buffer sizing.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/switch.c`
- Purpose: main guest world-switch implementation for nVHE, including trap activation/deactivation, VGIC/timer/debug/PMU context switching, exit fixup, and panic handling.
- Important symbols/config: percpu `kvm_host_data`, `kvm_hyp_ctxt`, `kvm_hyp_vector`; `__kvm_vcpu_run()` is the core run loop; `__activate_traps()`/`__deactivate_traps()` program EL2 state; `hyp_exit_handlers[]` and `pvm_exit_handlers[]` define guest-exit policy; `hyp_panic()` unwinds to host panic.
- Dependencies/integration: coordinates with `host.S`, `sysreg-sr.c`, `timer-sr.c`, `tlb.c`, `pkvm.c`, sysreg handlers, VGIC/debug/fpsimd code, and tracing.
- Risks/study notes: exit handling differs for protected guests; speculative-AT workarounds require carefully ordered `TCR`/`SCTLR` programming; PMR masking, timer trapping, and debug buffer save/restore all have strict ordering constraints around guest entry/exit.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/sys_regs.c`
- Purpose: protected-VM sysreg policy layer that synthesizes sanitized ID registers and handles trapped system register accesses inside EL2.
- Important symbols/config: cached sanitized host feature registers `id_aa64*`; feature restriction tables `pvmid_*`; `kvm_init_pvm_id_regs()` materializes guest ID register values; `pvm_sys_reg_descs[]` classifies sysregs as hyp-handled, host-handled, or restricted; `kvm_handle_pvm_sysreg()`/`kvm_handle_pvm_restricted()` are the runtime dispatchers.
- Dependencies/integration: used from protected guest exit handling in `switch.c`; depends on KVM sysreg descriptor machinery from `../../sys_regs.h` and feature predicates like `vm_has_sve()`/`vm_has_ptrauth()`.
- Risks/study notes: the table must remain strictly sorted and unique (`kvm_check_pvm_sysreg_table()` enforces this); protected VMs default to deny/UNDEF for anything not explicitly listed; host-handled sysregs are intentionally punted back out of EL2.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/sysreg-sr.c`
- Purpose: compact save/restore wrappers for non-VHE host/guest sysreg context.
- Important symbols/config: `__sysreg_save_state_nvhe()` saves EL1/common/user/EL2-return state; `__sysreg_restore_state_nvhe()` restores it using saved `MIDR_EL1`/`MPIDR_EL1`.
- Dependencies/integration: called by the run loop in `switch.c`; built on helper families from `hyp/sysreg-sr.h`.
- Risks/study notes: tiny file but ABI-critical because ordering and coverage determine whether host/guest register state leaks across world switches.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/timer-sr.c`
- Purpose: EL2 timer trap programming for non-VHE/hVHE guests and a helper for host `CNTVOFF_EL2`.
- Important symbols/config: `__kvm_timer_set_cntvoff()`, `__timer_disable_traps()`, `__timer_enable_traps()`; trap bit handling depends on `has_hvhe()`, protected mode, host timer offset configuration, and `has_broken_cntvoff()`.
- Dependencies/integration: invoked from host hypercalls and guest switch paths.
- Risks/study notes: CNTHCTL bit placement differs under hVHE (`<< 10`); protected mode intentionally leaves physical counter accessible because it does not offset it.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/tlb.c`
- Purpose: TLB and VM context invalidation helpers that can temporarily switch EL2 into another VMID context safely.
- Important symbols/config: `enter_vmid_context()`/`exit_vmid_context()` manage stage-2 context switches and speculative-AT workarounds; exported helpers are `__kvm_tlb_flush_vmid_ipa*()`, `__kvm_tlb_flush_vmid_range()`, `__kvm_tlb_flush_vmid()`, `__kvm_flush_cpu_context()`, `__kvm_flush_vm_context()`.
- Dependencies/integration: called from host hypercall handlers and memory-management paths; depends on current host/guest context in `kvm_host_data` and on `host_mmu`.
- Risks/study notes: barrier strength (`ish` vs `nsh`) is deliberate and tied to invalidation scope; switching VMIDs out of context is subtle on CPUs with speculative AT errata because EL1 walks must be suppressed before swapping `VTTBR_EL2`.

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/trace.c`
- Purpose: nVHE tracing backend built around a per-CPU simple ring buffer, with load/unload and reader control exposed via host hypercalls.
- Important symbols/config: per-CPU `__simple_rbs`; global `trace_buffer` tracks backing pages and lock; public hooks include `tracing_reserve_entry()`, `tracing_commit_entry()`, `__tracing_load()`, `__tracing_unload()`, `__tracing_enable()`, `__tracing_swap_reader()`, `__tracing_update_clock()`, `__tracing_reset()`.
- Dependencies/integration: includes `simple_ring_buffer.c` directly, uses hyp clock support, and admits/releases host memory through pKVM donation or pinning helpers depending on mode. Wired into host HVC handling in `hyp-main.c`.
- Risks/study notes: descriptor validation treats host input as untrusted and checks structure bounds, CPU numbering, and backing-page counts; protected mode switches between full donation for backing pages and per-page pinning for reader/writer mappings; clock updates spin until no CPU is mid-write.
