## `sources/bpf-next/arch/arm64/kvm/sys_regs.c`
Core arm64 KVM sysreg trap/emulation engine. It decodes guest system-register and CP14/CP15 accesses, routes them through descriptor tables, maintains reset/user-visible state, and bridges guest-visible architectural state to backing `vcpu->arch` storage, loaded CPU registers, timer state, VGIC, PMU, nested virt, and KVM userspace register ABI.

- Purpose: centralize all guest sysreg behavior for AArch64 and trapped AArch32 coprocessor accesses, including trap handling, reset, userspace `KVM_{GET,SET}_ONE_REG`, trap table validation, and debugfs dumps.
- Important symbols/configuration: `struct sr_loc` plus `locate_register()` decide whether a sysreg lives in memory, loaded CPU state, mapped EL2→EL1 state, translated state, or “special” handling; `vcpu_read_sys_reg()` / `vcpu_write_sys_reg()` are the main data path. `sys_reg_descs[]`, `sys_insn_descs[]`, `cp14_regs[]`, `cp15_regs[]`, and related macros (`ID_FILTERED`, `EL2_REG_*`, `PMU_*`) are the register ABI tables and must remain sorted. `perform_access()`, `emulate_sys_reg()`, `kvm_handle_sys_reg()`, `kvm_handle_cp{14,15}_{32,64}()` are the trap front-ends.
- Feature shaping: ID register sanitization is explicit and policy-heavy: `__kvm_read_sanitised_id_reg()`, `sanitise_id_*()`, `arm64_check_features()`, and `set_id_reg()` constrain what userspace can expose. Visibility hooks (`id_visibility`, `sve_visibility`, `mte_visibility`, `el2_visibility`, etc.) dynamically hide or RAZ/WI registers by guest configuration.
- Major integrations: arch timer (`access_arch_timer`, `arch_timer_{get,set}_user`), VGIC sysregs and SGI/EOI paths (`access_gic_*`, `vgic_v3_dispatch_sgi()`), PMU virtualization (`access_pm*`, `kvm_pmu_*`), nested virtualization/TLBI/AT instruction emulation (`handle_at_*`, `handle_tlbi_*`, `kvm_nested_s2_unmap()`), debug ownership (`kvm_debug_set_guest_ownership()`), debugfs (`kvm_sys_regs_create_debugfs()`), and VM trap configuration (`kvm_calculate_traps()`, `kvm_finalize_sys_regs()`).
- Risks: descriptor ordering is correctness-critical and only checked at init; visibility and writable-mask rules are ABI-sensitive; EL2/EL1 mapped-register logic depends on VHE/E2H/NV state and is easy to get subtly wrong; TLBI emulation intentionally drops MMU locks and relies on architectural ordering assumptions; many paths preserve historical userspace ABI quirks, so “cleanup” can break migration or old VMM behavior.
- Study notes: start from `struct sys_reg_desc`, then follow `kvm_handle_sys_reg()` → `triage_sysreg_trap()` → `perform_access()` → specific accessors. Separately read the ID-reg pipeline (`reset`/`get_user`/`set_user`) and the sysreg storage path (`locate_register`, `read_sr_from_cpu`, `write_sr_to_cpu`), since those two mechanisms explain most of the file.

## `sources/bpf-next/arch/arm64/kvm/sys_regs.h`
Local header defining the sysreg descriptor model, decode helpers, visibility policy bits, bsearch-based lookup, and convenience macros used to build the trap tables.

- Purpose: provide the shared ABI between trap handlers and register tables.
- Important symbols/configuration: `struct sys_reg_params` is the decoded access tuple; `struct sys_reg_desc` packages encoding, guest trap callback, reset callback, backing `reg` index, userspace accessors, and runtime visibility. `REG_HIDDEN`, `REG_RAZ`, and `REG_USER_WI` define per-register policy overlays.
- Dependencies: relies on generic sysreg encoding macros (`sys_reg_*`), `NR_SYS_REGS`, and `__vcpu_*` accessors from arm64 KVM headers; uses `__inline_bsearch()` via `find_reg()`.
- Integration role: every descriptor table in `sys_regs.c` and VGIC sysreg files is built with `SYS_DESC`, `CP15_SYS_DESC`, `AA32`, `ID_REG_LIMIT_FIELD_ENUM`, and related macros from here.
- Risks: `cmp_sys_reg()` / `find_reg()` assume strict table ordering; `reset_unknown()` writes a conspicuous poison value, so any unexpected exposure points to reset-path bugs; visibility flags affect both guest trap handling and userspace register ABI.
- Study notes: understand `reg_to_encoding()`, `esr_sys64_to_params()`, `esr_cp1x_32_to_params()`, and `find_reg()` first; the rest of the subsystem is mostly data-driven on top of these helpers.

## `sources/bpf-next/arch/arm64/kvm/trace.h`
Thin aggregator header for arm64 KVM tracepoint definitions.

- Purpose: include the two tracepoint definition headers that make up the arm64 KVM trace namespace.
- Important symbols/configuration: includes `trace_arm.h` and `trace_handle_exit.h`; guarded by `_TRACE_ARM64_KVM_H`.
- Dependencies: relies on the Linux tracepoint generation model where included headers define `TRACE_EVENT`s and `define_trace.h` is emitted in those headers.
- Integration role: gives code a single local include for arm64 KVM tracing support.
- Risks: almost none locally; correctness is in the included trace headers.
- Study notes: this file is only a composition point.

## `sources/bpf-next/arch/arm64/kvm/trace_arm.h`
Main arm64 KVM tracepoint definitions for guest entry/exit, faults, MMIO, cache toggles, timer activity, and nested exception/sysreg forwarding paths.

- Purpose: declare runtime observability points for the generic arm64 KVM execution path.
- Important symbols/configuration: trace events include `kvm_entry`, `kvm_exit`, `kvm_guest_fault`, `kvm_mmio_emulate`, `kvm_set_way_flush`, `kvm_toggle_cache`, timer events (`kvm_timer_*`), and nested virtualization events (`kvm_nested_eret`, `kvm_inject_nested_exception`, `kvm_forward_sysreg_trap`).
- Dependencies: uses arm64 exception-class helpers, timer helpers, `vcpu` register accessors, and symbolic trace print maps such as `kvm_arm_exception_type`, `kvm_mode_names`.
- Integration role: consumed by trap/emulation code like `sys_regs.c`, timer code, and nested-virt paths for diagnostics and performance analysis.
- Risks: tracepoints embed architectural fields and raw values; schema changes affect tooling/parsers. They also dereference `vcpu` state in fast paths, so trace enablement cost matters.
- Study notes: useful for reconstructing runtime control flow; especially relevant when studying sysreg traps and timer emulation.

## `sources/bpf-next/arch/arm64/kvm/trace_handle_exit.h`
Tracepoints focused on VM-exit handling, sysreg accesses, HVC/WFx events, and guest debug state changes.

- Purpose: provide observability for exit reasons and sysreg trap handling details.
- Important symbols/configuration: `kvm_wfx_arm64`, `kvm_hvc_arm64`, `kvm_arm_set_dreg32`, `kvm_handle_sys_reg`, `kvm_sys_access`, and `kvm_set_guest_debug`.
- Dependencies: includes `sys_regs.h` so `kvm_sys_access` can log decoded `sys_reg_params` and `sys_reg_desc`.
- Integration role: `perform_access()` in `sys_regs.c` emits `trace_kvm_sys_access`, making this file directly relevant to understanding trapped register traffic.
- Risks: `kvm_sys_access`’s fast-assign block redundantly assigns `Op0` twice; harmless, but a sign these trace schemas deserve scrutiny. Trace payloads are ABI-like for tracing consumers.
- Study notes: if investigating which descriptors are actually hit, this is the tracepoint set to watch.

## `sources/bpf-next/arch/arm64/kvm/trng.c`
Implements KVM handling for the ARM SMCCC TRNG hypercall interface.

- Purpose: emulate TRNG version/features/UUID/random-data calls for guests through SMCCC.
- Important symbols/configuration: local status codes (`TRNG_SUCCESS`, `TRNG_INVALID_PARAMETER`, etc.), `TRNG_MAX_BITS64`, fixed `arm_smc_trng_uuid`, `kvm_trng_do_rnd()`, and `kvm_trng_call()`.
- Dependencies: SMCCC argument/return helpers (`smccc_get_*`, `smccc_set_retval`), kernel RNG (`get_random_long()`), bitmap helpers, and KVM vCPU context.
- Integration role: plugs into the hypercall handling path so guests can obtain entropy without direct firmware involvement.
- Risks: random bits are assembled into SMCCC return registers manually, so width/ordering mistakes would be guest-visible ABI bugs; only up to 192 bits are supported per call; feature surface is intentionally narrow.
- Study notes: simple file; the main thing to verify is return register packing for 32-bit vs 64-bit calls and the parameter bound `num_bits <= 3 * size`.

## `sources/bpf-next/arch/arm64/kvm/va_layout.c`
Builds and patches the EL2 virtual-address layout used by KVM hyp code on arm64.

- Purpose: derive a hypervisor VA tagging scheme, compute `hyp_physvirt_offset`, relocate `.hyp.reloc` references, and generate alternative instruction sequences that translate kernel VA to hyp VA or embed fixed constants.
- Important symbols/configuration: `tag_lsb`, `tag_val`, `va_mask`, `__early_kern_hyp_va()`, `kvm_hyp_va_bits()`, `kvm_compute_layout()`, `kvm_apply_hyp_relocations()`, `kvm_update_va_mask()`, `kvm_patch_vector_branch()`, `generate_mov_q()`, `kvm_get_kimage_voffset()`, `kvm_compute_final_ctr_el0()`.
- Dependencies: memory layout symbols (`__hyp_text_start`, `__hyp_idmap_text_start`, relocation section bounds), alternative patching, AArch64 instruction encoders, randomization config, and host address-space properties.
- Integration role: this is low-level EL2 bring-up machinery; later hyp code assumes the computed VA transform and relocation fixups are correct.
- Risks: address-tag math is architecture-sensitive and tightly coupled to VA-bit assumptions; wrong patch sequences would break EL2 entry or hardening vectors catastrophically. The code deliberately NOPs translation in VHE or degenerate layouts, so feature-dependent paths matter.
- Study notes: read this with the arm64 hyp mapping model in mind. The five-instruction pattern in `kvm_update_va_mask()` is especially important because it codifies the runtime VA transform.

## `sources/bpf-next/arch/arm64/kvm/vgic-sys-reg-v3.c`
Userspace-facing sysreg accessor table for VGICv3/vGIC EL1/EL2 CPU interface registers.

- Purpose: expose/restorable virtual GIC CPU interface state through KVM register/device APIs.
- Important symbols/configuration: `set/get_gic_ctlr`, `set/get_gic_pmr`, `set/get_gic_bpr{0,1}`, `set/get_gic_grpen{0,1}`, APR helpers, `set/get_gic_sre`, `set/get_gic_ich_*`, and `gic_v3_icc_reg_descs[]`. `attr_to_id()` maps VGIC device attributes to one-reg encodings.
- Dependencies: `vgic_get_vmcr()` / `vgic_set_vmcr()`, `vgic_v3_max_apr_idx()`, global `kvm_vgic_global_state.ich_vtr_el2`, sysreg descriptor machinery from `sys_regs.h`, and NV visibility checks.
- Integration role: bridges KVM device ioctls for VGIC CPU sysregs to the generic sysreg userspace access helpers (`kvm_sys_reg_{get,set}_user`), with special validation for architecturally constrained fields.
- Risks: migration/state restore ABI is here; field validation must match hardware capabilities exactly. EL2 register exposure is hidden unless NV is enabled, so userspace tooling must cope with dynamic register sets.
- Study notes: compare this table with trap-time handling in `sys_regs.c`: this file is about save/restore/userspace, not guest trap emulation.

## `sources/bpf-next/arch/arm64/kvm/vgic/trace.h`
Minimal tracepoint definition file for VGIC pending-state updates.

- Purpose: export a VGIC-specific trace event.
- Important symbols/configuration: `TRACE_EVENT(vgic_update_irq_pending)`.
- Dependencies: standard tracepoint machinery only.
- Integration role: supports debugging interrupt state transitions inside VGIC code.
- Risks: very low; trace schema stability only.
- Study notes: useful but intentionally small.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-debug.c`
Debugfs/seq-file dumping for VGIC distributor, IRQ state, and ITS device/event tables.

- Purpose: provide human-readable inspection of virtual interrupt controller state.
- Important symbols/configuration: `struct vgic_state_iter` and helpers for walking distributor/private IRQ/SPI/LPI space; `vgic_debug_*` seq ops print distributor and IRQ fields. `struct vgic_its_iter` and `vgic_its_debug_*` walk ITS device and ITE lists. Entry points are `vgic_debug_init()` and `vgic_its_debug_init()`.
- Dependencies: debugfs/seq_file, VGIC core APIs (`vgic_get_irq`, `vgic_get_vcpu_irq`, `vgic_put_irq`), xarray for LPIs, ITS lists, irqchip pending-state query for SGI-backed HW IRQs.
- Integration role: debug-only observability for live VM VGIC/ITS state, mounted under KVM debugfs.
- Risks: iterators rely on live data structures and mixed locking models (`irq_lock`, RCU, ITS mutex); debug output can race with state changes but is designed for inspection, not strict snapshots. The seq walkers must carefully manage lifetime and end conditions.
- Study notes: helpful for understanding how VGIC state is partitioned: distributor-global SPIs/LPIs, per-vCPU private IRQs, and ITS device/event mappings.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-init.c`
Lifecycle and platform bring-up code for in-kernel VGIC instances across GICv2/v3/v5.

- Purpose: create, initialize, reset, map, and destroy VGIC state; wire per-vCPU private IRQs; finalize GIC-related ID registers; initialize host-side VGIC hardware support and maintenance IRQs.
- Important symbols/configuration: `kvm_vgic_create()`, `vgic_init()`, `vgic_lazy_init()`, `kvm_vgic_map_resources()`, `kvm_vgic_finalize_idregs()`, `kvm_vgic_hyp_init()`, `kvm_vgic_init_cpu_hardware()`, plus private IRQ allocation helpers and VCPU init/reset/destroy paths.
- Dependencies: VM/vCPU locking (`kvm->lock`, `config_lock`, `slots_lock`, per-vCPU mutexes), model-specific backends (`vgic_v2_*`, `vgic_v3_*`, `vgic_v4_*`, `vgic_v5_*`), timer reinit for GICv5, irq routing setup, and KVM ID-reg helpers.
- Integration role: this is the orchestration layer connecting generic KVM VM lifecycle to the chosen virtual GIC model and its MMIO/sysreg resources.
- Risks: concurrency is the main complexity; creation explicitly synchronizes against vCPU creation and ioctls to avoid inconsistent per-vCPU IRQ arrays. ID register fixups are ABI-sensitive and depend on whether an in-kernel irqchip exists. Cleanup paths have to distinguish failed vCPU creation from normal teardown.
- Study notes: read the comment blocks; they explain the intended staging model clearly. The interaction between `kvm_vgic_create()`, `vgic_init()`, and `kvm_vgic_map_resources()` is the key lifecycle sequence.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-irqfd.c`
IRQ routing and irqfd/MSI injection hooks for VGIC-backed KVM guests.

- Purpose: connect KVM generic IRQ routing entries to VGIC SPI or ITS MSI injection.
- Important symbols/configuration: `vgic_irqfd_set_irq()` injects routed SPIs; `kvm_set_routing_entry()` validates and installs routing callbacks; `kvm_set_msi()` and `kvm_arch_set_irq_inatomic()` handle MSI and atomic irqfd fast paths; `kvm_vgic_setup_default_irq_routing()` prebuilds default SPI routing.
- Dependencies: KVM IRQ routing core, VGIC injection APIs (`kvm_vgic_inject_irq`, `vgic_its_inject_msi`, `vgic_its_inject_cached_translation`), ITS availability checks, and `trace/events/kvm.h`.
- Integration role: gives userspace and irqfd a way to inject interrupts into the in-kernel virtual interrupt controller using standard KVM routing APIs.
- Risks: routing semantics differ for level vs edge/MSI paths; the atomic fast path intentionally only handles cases that are safe without sleeping. SPI numbering is offset by `VGIC_NR_PRIVATE_IRQS`, so routing bugs become guest-visible immediately.
- Study notes: concise file; best read alongside `kvm_vgic_setup_default_irq_routing()` in init code and the core injection functions it delegates to.
