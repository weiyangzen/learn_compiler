## `sources/bpf-next/arch/x86/kernel/tsc.c`
Purpose: core x86 TSC bring-up, calibration, sched_clock conversion, clocksource registration, cpufreq interaction, suspend/resume continuity, and watchdog/reliability policy.

- Important symbols: global `cpu_khz`, `tsc_khz`, `tsc_unstable`, `tsc_clocksource_reliable`, `tsc_force_recalibrate`; per-CPU `cyc2ns`; clocksources `clocksource_tsc_early`/`clocksource_tsc`; ART metadata `art_base_clk`/`have_art`.
- Conversion path: `__cycles_2_ns()` uses per-CPU `cyc2ns_data` latched by `seqcount_latch_t`; `__set_cyc2ns_scale()` recalculates multiplier/shift while preserving continuity via `cyc2ns_offset`.
- Calibration flow: early CPUID/MSR/PIT via `native_calibrate_cpu_early()`, later fallback/refinement via PIT+HPET/PMTimer (`pit_hpet_ptimer_calibrate_cpu()` and delayed `tsc_refine_calibration_work()`), plus optional boot params `tsc=` and `tsc_early_khz`.
- Integration: feeds `sched_clock`, delay calibration (`loops_per_jiffy`, `use_tsc_delay()`), LAPIC timer period, clocksource/vDSO mode, and calls into `tsc_sync` helpers (`tsc_store_and_check_tsc_adjust()`, `tsc_verify_tsc_adjust()`).
- Config and feature gates: `CONFIG_PARAVIRT`, `CONFIG_CPU_FREQ`, `CONFIG_SMP`, `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_TSC`; behavior also depends on CPUID features such as `CONSTANT_TSC`, `NONSTOP_TSC`, `TSC_ADJUST`, `ART`, `TSC_KNOWN_FREQ`.
- Risks: calibration is deliberately heuristic and hardware-specific; cpufreq on SMP forces instability; suspend/resume and async TSC resets require offset repair; wrong reliability assumptions can destabilize timekeeping or watchdog behavior.
- Study notes: follow boot sequence `tsc_early_init()` -> `tsc_init()` -> `init_tsc_clocksource()`, and separately trace instability paths through `mark_tsc_unstable()` and `unsynchronized_tsc()`.

## `sources/bpf-next/arch/x86/kernel/tsc_msr.c`
Purpose: enumerates CPU/TSC frequency from MSRs for specific Intel Atom-family SoCs where timer-based calibration is weak or unavailable.

- Important symbols: `struct freq_desc`, `struct muldiv`, SoC tables `freq_desc_*`, CPU match table `tsc_msr_cpu_ids`, exported helper `cpu_khz_from_msr()`.
- Implementation: reads ratio from `MSR_PLATFORM_INFO` or `MSR_IA32_PERF_STATUS`, reads frequency selector from `MSR_FSB_FREQ`, then computes reference/bus frequency via either exact fixed frequencies or a simplified PLL multiplier/divider model.
- Dependencies: `x86_match_cpu()`, MSR helpers, Intel family IDs, `lapic_timer_period`, and TSC feature forcing via `setup_force_cpu_cap()`.
- Integration role: used by early TSC calibration code in `tsc.c`; marks `X86_FEATURE_TSC_KNOWN_FREQ` and `X86_FEATURE_TSC_RELIABLE`, which suppress later watchdog/refinement behavior.
- Risks: table-driven mapping is SoC-specific and fragile if a new `MSR_FSB_FREQ` index appears; unknown indices log an error and produce zero frequency.
- Study notes: compare `use_msr_plat` vs `MSR_IA32_PERF_STATUS` paths and note that `TSC_REFERENCE_KHZ` is a modeling constant, not a measured crystal.

## `sources/bpf-next/arch/x86/kernel/tsc_sync.c`
Purpose: validates and repairs inter-CPU TSC synchronization, especially via `MSR_IA32_TSC_ADJUST`, and periodically rechecks for firmware-induced drift.

- Important symbols: per-CPU `struct tsc_adjust`, global `tsc_async_resets`, timer `tsc_sync_check_timer`, SMP test state `start_count`, `stop_count`, `test_runs`, `max_warp`, `random_warps`.
- Adjustment logic: `tsc_store_and_check_tsc_adjust()` records boot values, normalizes package-local CPUs, and optionally skips expensive warp tests when `TSC_ADJUST` is sufficient.
- Warp test: `check_tsc_warp()` runs a two-CPU spinlock-based measurement loop and detects backwards TSC movement; `check_tsc_sync_source()` and `check_tsc_sync_target()` coordinate retries and compensation.
- Integration: called from TSC init/resume paths in `tsc.c`; can ultimately schedule `mark_tsc_unstable("check_tsc_sync_source failed")`.
- Config split: non-SMP build only stores/sanitizes adjust MSR; SMP build includes package comparison, active synchronization, and retry-based correction.
- Risks: logic assumes only two CPUs participate and relies on boot/hotplug serialization; false positives/negatives are possible under unusual firmware, NMI timing, or asynchronous socket reset behavior.
- Study notes: distinguish three layers: boot-value sanity, periodic MSR verification, and active warp measurement.

## `sources/bpf-next/arch/x86/kernel/umip.c`
Purpose: emulates user-mode execution of UMIP-protected instructions so legacy applications keep working without exposing sensitive descriptor-table state.

- Important symbols: opcode IDs `UMIP_INST_*`, dummy addresses `UMIP_DUMMY_GDT_BASE`/`UMIP_DUMMY_IDT_BASE`, `identify_insn()`, `emulate_umip_insn()`, `fixup_umip_exception()`.
- Emulated instructions: `SGDT`, `SIDT`, `SMSW`, `SLDT`, `STR`; results are either dummy descriptor table bases/limits or sanitized selector/CR0-derived values.
- Dependencies: x86 instruction decoder (`insn*` APIs), segment-aware effective address resolution (`insn_get_addr_ref()`), user copy helpers, signal helpers, and `CONFIG_MODIFY_LDT_SYSCALL` for LDT-aware `SLDT`.
- Integration role: expected to be called from the #GP path; on success it advances `regs->ip` and writes results into user memory or the saved register image.
- Risks: only recognized opcode forms are emulated; failures to fetch/decode/copy fall back to normal fault behavior, and incorrect operand interpretation would corrupt user-visible register/memory state.
- Study notes: the decoder path is security-sensitive; `identify_insn()` explicitly rejects reg-form encodings that map to non-UMIP system instructions.

## `sources/bpf-next/arch/x86/kernel/unwind_frame.c`
Purpose: frame-pointer-based kernel unwinder for x86 tasks, including special handling for entry code, encoded `pt_regs`, and last-frame edge cases.

- Important symbols: `unwind_get_return_address*()`, `update_stack_state()`, `unwind_next_frame()`, `__unwind_start()`, helpers for last/aligned/ftrace frames and `decode_frame_pointer()`.
- Core behavior: uses frame pointers or encoded `pt_regs` markers to walk stack frames safely across stack segments tracked by `get_stack_info()`.
- Dependencies: `task_pt_regs()`, `get_frame_pointer()`, `unwind_recover_ret_addr()`, stack metadata APIs, and `CONFIG_X86_32` / `CONFIG_X86_64` layout differences.
- Integration role: one backend behind generic unwind interfaces; exports return-address accessors and state initialization for stack traces.
- Risks: depends on valid frame-pointer conventions; detects but cannot always recover from concurrent stack mutation in non-current tasks, malformed frame pointers, or entry-code gaps.
- Study notes: the special casing around `last_frame`, aligned frames, and ftrace frames is key to unwinding across early boot/entry stubs.

## `sources/bpf-next/arch/x86/kernel/unwind_guess.c`
Purpose: minimal fallback unwinder that scans stack memory for plausible kernel return addresses instead of using frame pointers or ORC metadata.

- Important symbols: `state->sp`, `unwind_get_return_address()`, `unwind_next_frame()`, `__unwind_start()`.
- Implementation: linearly walks words on the current/next stack regions and treats any `__kernel_text_address()` value as a return address candidate.
- Dependencies: stack metadata via `get_stack_info()` and return-address recovery via `unwind_recover_ret_addr()`.
- Integration role: lowest-fidelity unwind backend; provides the same exported interface as other unwinders with almost no structural assumptions.
- Risks: heuristic-only, high false-positive potential, no return-address pointer support, and limited diagnostic value beyond rough stack sampling.
- Study notes: useful mainly as a contrast with `unwind_frame.c` and `unwind_orc.c`; correctness relies far more on address plausibility than call-frame structure.

## `sources/bpf-next/arch/x86/kernel/unwind_orc.c`
Purpose: ORC metadata-driven unwinder for x86, including vmlinux, module, BPF JIT, ftrace trampoline, and signal/iret frame support.

- Important symbols: ORC table boundaries `__start_orc_unwind*`, lookup helpers `__orc_find()`/`orc_find()`, fallback entries `orc_fp_entry` and `null_orc_entry`, `unwind_init()`, `unwind_next_frame()`.
- Lookup design: fast block lookup via `orc_lookup[]` for main kernel text, slow binary search for init text, separate module lookup, BPF frame-pointer fallback, and dynamic ftrace trampoline remapping.
- Frame reconstruction: decodes ORC `sp_reg`, `bp_reg`, and `type` (`CALL`, `REGS`, `REGS_PARTIAL`, `END_OF_STACK`) to derive prior `ip/sp/bp` and register frame ownership.
- Dependencies: objtool-generated ORC sections, module arch metadata, BPF/ftrace helpers, stack metadata, `pt_regs` layout, and `CONFIG_MODULES` / `CONFIG_DYNAMIC_FTRACE` / `CONFIG_BPF_JIT`.
- Integration role: primary high-fidelity unwinder when ORC is present; `unwind_init()` validates tables and initializes the fast lookup index.
- Risks: corrupted ORC data disables or degrades unwinding; missing ORC entries fall back to frame-pointer assumptions and mark the unwind unreliable.
- Study notes: focus on `orc_find()` and the `ORC_TYPE_*` cases; that is where build-time metadata becomes concrete runtime stack-walking rules.

## `sources/bpf-next/arch/x86/kernel/uprobes.c`
Purpose: x86-specific user-space probe support, including instruction validation, out-of-line execution, optimized trampoline-based patching, and uretprobe/syscall trampolines.

- Important symbols: opcode allowlists `good_insns_*`, `uprobe_init_insn()`, `arch_uprobe_analyze_insn()`, RIP-relative rewrite helpers, XOL ops tables, optimized patching helpers `int3_update()` / `swbp_optimize()`, syscalls `uprobe` and `uretprobe`.
- Instruction analysis: decodes candidate instructions, rejects unsafe prefixes/system instructions, recognizes branch/push instructions for software emulation, and annotates fixups like `UPROBE_FIX_IP`, `UPROBE_FIX_CALL`, and RIP-scratch-register handling.
- XOL path: `arch_uprobe_pre_xol()` arms single-step and redirects `ip` to copied instruction; `arch_uprobe_post_xol()` restores trap state, adjusts `ip/sp`, and optionally synthesizes `SIGTRAP`.
- Optimization path: on x86-64, NOP-sized probes can be replaced with `call` to a per-mm executable trampoline page using multi-step INT3-assisted text patching to avoid `stop_machine()`.
- Dependencies: x86 decoder/effective-address helpers, `uprobes` core callbacks, shadow stack helpers, VMA/mm locking, user copy, text poking sync, and `CONFIG_X86_64` / `CONFIG_IA32_EMULATION`.
- Risks: correctness is instruction-form sensitive; RIP-relative rewriting is subtle, trampoline reachability is limited to rel32 range, and patching races are handled carefully but remain high-risk code.
- Study notes: follow three phases separately: validation/analyze, pre/post XOL execution, and optimized probe replacement.

## `sources/bpf-next/arch/x86/kernel/verify_cpu.S`
Purpose: shared 32-bit assembly routine used during early boot/bring-up to verify required CPU features for long mode and SSE, with vendor-specific MSR fixups.

- Important symbols: local function `verify_cpu`, `SSE_MASK`, `REQUIRED_MASK0/1`, vendor detection logic, `MSR_IA32_MISC_ENABLE`, `MSR_K7_HWCR`.
- Flow: clears risky flags, checks CPUID availability, verifies basic and extended CPUID leaves, tests required feature masks, optionally clears Intel XD-disable, and on AMD may force-enable SSE before retrying.
- Dependencies: included from multiple startup assembly files rather than linked as a standalone object; depends on feature-mask headers and MSR index definitions.
- Integration role: early hard gate before continuing boot or secondary CPU startup; returns `0` in `%eax` on success and `1` on failure.
- Risks: runs in fragile early-boot context, assumes 32-bit execution environment, and mutates MSRs as a side effect.
- Study notes: vendor-specific branches are narrowly scoped; the final success criterion is purely the masked CPUID feature tests plus the SSE retry path for AMD.

## `sources/bpf-next/arch/x86/kernel/vm86_32.c`
Purpose: 32-bit vm86 syscall implementation and emulator for selected privileged real-mode instructions, plus optional vm86 IRQ forwarding support.

- Important symbols: syscalls `vm86old`/`vm86`, state save/restore `save_v86_state()`, entry helper `do_sys_vm86()`, fault/trap handlers `handle_vm86_fault()` / `handle_vm86_trap()`, interrupt emulation `do_int()`, IRQ helper table `vm86_irqs`.
- Core behavior: copies user vm86 register state into a kernel shadow, enters vm86 mode with sanitized flags, emulates `pushf`, `popf`, `int`, `iret`, `cli`, and `sti`, and returns to userspace with reason codes like `VM86_INTx`, `VM86_STI`, `VM86_UNKNOWN`.
- Dependencies: `struct vm86` thread state, user-access primitives, segment save/load helpers, low-address mapping policy via `security_mmap_addr(0)`, IRQ APIs, and 32-bit register layout.
- Integration role: legacy compatibility layer for DOS emulators and BIOS-style tools; also manages per-task vm86 stack/sysenter state while active.
- Risks: explicitly documents imperfect interrupt semantics; many user-memory accesses can fault mid-emulation; security exposure is reduced by refusing use when low VA mapping is disallowed.
- Study notes: study `VEFLAGS` vs architectural `EFLAGS`; much of the complexity is about virtualizing IF/VIF/VIP and safe stack manipulation in user memory.

## `sources/bpf-next/arch/x86/kernel/vmcore_info_32.c`
Purpose: exports 32-bit x86 crash-dump metadata for tools consuming `vmcoreinfo`.

- Important symbols: `arch_crash_save_vmcoreinfo()`, optional `node_data` symbol/length export, optional `X86_PAE` config tag.
- Dependencies: `linux/vmcore_info.h`, `linux/pgtable.h`, and `asm/setup.h`.
- Integration role: architecture hook invoked during crash dump setup to publish layout/config facts needed by dump analysis tools.
- Risks: minimal logic; correctness depends on symbol/config names matching dump-tool expectations.
- Study notes: compare with the richer 64-bit variant to see which architecture properties are considered essential.

## `sources/bpf-next/arch/x86/kernel/vmcore_info_64.c`
Purpose: exports 64-bit x86 crash-dump metadata including paging, KASLR, and SME-related state.

- Important symbols: `arch_crash_save_vmcoreinfo()`, exported numbers/symbols `phys_base`, `init_top_pgt`, `KERNEL_IMAGE_SIZE`, `sme_mask`, and appended strings for `pgtable_l5_enabled` and `KERNELOFFSET`.
- Dependencies: `sme_me_mask`, `kaslr_offset()`, paging globals, `VMCOREINFO_*` helpers, and optional NUMA data export.
- Integration role: provides crash dump tooling enough information to reconstruct virtual/physical layout on x86-64 systems with features like 5-level paging or SME.
- Risks: appended string format is ABI-like for crash tools; changing names or semantics would break consumers.
- Study notes: this file is small but externally significant because it bridges kernel internals to postmortem tooling.

## `sources/bpf-next/arch/x86/kernel/vmlinux.lds.S`
Purpose: x86 kernel linker script defining load addresses, section ordering, alignment, runtime-discard policy, ORC placement, mitigation metadata sections, and build-time layout assertions.

- Important symbols/sections: `_text`, `_etext`, `_sdata`, `_edata`, `__init_begin/end`, `__bss_start/stop`, `__end_of_kernel_reserve`, `__brk_base/limit`, `ORC_UNWIND_TABLE`, `PERCPU_SECTION`, mitigation site arrays, special `BSS_DECRYPTED`/`KEXEC_RELOCATE_KERNEL`.
- Configuration control: heavy use of `CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_AMD_MEM_ENCRYPT`, `CONFIG_KEXEC_CORE`, `CONFIG_MITIGATION_*`, `CONFIG_X86_KERNEL_IBT`, `CONFIG_FINEIBT`, `CONFIG_COMPILE_TEST`, and more.
- Dependencies: generic linker macros from `asm-generic/vmlinux.lds.h`, x86-specific offsets/page constants, ORC lookup headers, mitigation thunk symbols, and exported startup note symbols.
- Integration role: establishes kernel binary ABI/layout for boot, alternatives patching, unwinding, percpu placement, crash tooling, and memory reservation logic.
- Risks: layout/alignment bugs here are catastrophic; assertions guard large-page alignment, thunk aliasing, image size, and unexpected relocation-producing sections like `.got`/`.plt`.
- Study notes: treat it as policy, not just placement. The comments explain why many sections exist, especially around runtime patching, memory encryption, and unwinder metadata.

## `sources/bpf-next/arch/x86/kernel/vsmp_64.c`
Purpose: detects ScaleMP vSMP systems, programs their control registers, and optionally caps CPU count when native vSMP kernel support is absent.

- Important symbols: `detect_vsmp_box()`, `set_vsmp_ctl()`, `vsmp_cap_cpus()`, `vsmp_init()`, global `is_vsmp`.
- Dependencies: early PCI config reads, early ioremap, ScaleMP vendor/device IDs, `setup_max_cpus`, optional `/proc` IRQ affinity disabling, and `CONFIG_PCI` / `CONFIG_SMP` / `CONFIG_X86_VSMP`.
- Integration role: early platform quirk hook that modifies interrupt-routing policy and CPU bring-up limits on ScaleMP hardware.
- Risks: hardware-specific MMIO assumptions; misdetection or wrong topology decoding would either do nothing or artificially cap CPUs / alter interrupt handling.
- Study notes: the code is intentionally narrow; the main behavior split is between “supported vSMP kernel” and “generic kernel on vSMP hardware”.

## `sources/bpf-next/arch/x86/kernel/x86_init.c`
Purpose: defines default x86 platform initialization ops tables and no-op fallbacks for timers, IRQs, ACPI, PCI, IOMMU, hypervisor hooks, and wallclock handling.

- Important symbols: `x86_init`, `x86_cpuinit`, `x86_platform`, helper no-ops like `x86_init_noop()`, `bool_x86_init_noop()`, `iommu_init_noop()`, and `x86_wallclock_init()`.
- Design: centralized ops structs provide default PC behavior while allowing subarchitectures/hypervisors to override individual hooks.
- Dependencies: many arch subsystems including e820, APIC/IOAPIC, ACPI, HPET, RTC, realmode support, DMI, PCI, and TSC save/restore hooks.
- Integration role: foundational dispatch table for x86 boot/runtime platform behavior; many other files call through `x86_init.*` or `x86_platform.*`.
- Risks: seemingly trivial no-op defaults are architecture policy; forgetting to override a required hook on a non-PC platform can silently select incorrect behavior.
- Study notes: this file is the map of x86 platform indirection. Start here when tracing who selects calibration, RTC, IRQ, or hypervisor implementations.

## `sources/bpf-next/arch/x86/kvm/Kconfig`
Purpose: defines x86 KVM feature/configuration menu structure, dependencies, defaults, and selected helper infrastructure.

- Important symbols: `KVM_X86`, `KVM`, `KVM_INTEL`, `KVM_AMD`, `KVM_AMD_SEV`, `KVM_INTEL_TDX`, `KVM_IOAPIC`, `KVM_SMM`, `KVM_HYPERV`, `KVM_XEN`, `KVM_SW_PROTECTED_VM`, `KVM_MAX_NR_VCPUS`.
- Dependency model: `KVM_X86` is a derived umbrella symbol selected when Intel or AMD backends are enabled; many helper features are pulled in via `select`.
- Integration role: controls which source trees from `arch/x86/kvm` build, what host hardware/ABI features are assumed, and whether advanced confidential-computing or debug/proof options are compiled.
- Risks: several options are expert/debug-only but high impact, e.g. `KVM_WERROR`, `KVM_PROVE_MMU`, `KVM_INTEL_PROVE_VE`; defaults for SEV/TDX are enabled when dependencies permit.
- Study notes: read alongside the Makefile to see how config symbols map to object lists and compile-time behavior.

## `sources/bpf-next/arch/x86/kvm/Makefile`
Purpose: builds x86 KVM objects, wires in per-feature object lists, generates assembly offset headers, and enforces export-symbol policy.

- Important symbols: aggregate object lists `kvm-y`, `kvm-intel-y`, `kvm-amd-y`; generated header target `kvm-asm-offsets.h`; `ccflags-$(CONFIG_KVM_WERROR)`.
- Build structure: common x86 KVM core plus feature-conditioned objects for TDP MMU, IOAPIC/PIT/PIC, Hyper-V, Xen, SMM, VMX, TDX, SVM, and SEV.
- Dependencies: includes `virt/kvm/Makefile.kvm`; assembly entry objects depend on generated offsets header and pass `-iquote $(obj)`.
- Policy logic: recursive grep-based Make macros fail the build if `EXPORT_SYMBOL_GPL` or `EXPORT_SYMBOL` is used outside an allowlist, forcing internal exports to use `EXPORT_SYMBOL_FOR_KVM_INTERNAL`.
- Integration role: this is both build graph and policy enforcement for x86 KVM subtree hygiene.
- Risks: grep-based export checks are brittle to naming/layout changes but intentionally strict; object ordering matters for final module composition.
- Study notes: the export-check block is the unusual part here; it codifies subsystem boundary rules directly in the build.
