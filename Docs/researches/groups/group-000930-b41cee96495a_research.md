## `sources/bpf-next/arch/x86/kernel/itmt.c`
- Purpose: x86-side scheduler support for Intel Turbo Boost Max Technology 3.0; exposes per-CPU priority and a runtime enable switch so scheduler domain rebuilding can reflect asymmetric turbo capacity.
- Key symbols/config: `sched_core_priority` per-CPU storage, `sched_itmt_capable`, `sysctl_sched_itmt_enabled`, `sched_set_itmt_support()`, `sched_clear_itmt_support()`, `sched_set_itmt_core_prio()`, `arch_asym_cpu_priority()`. Debugfs files are `sched_itmt_enabled` and `sched_core_priority` under `arch_debugfs_dir`.
- Dependencies/integration: relies on debugfs helpers, `x86_topology_update`, `rebuild_sched_domains()`, and an external pstate/driver path that first programs priorities then calls `sched_set_itmt_support()`.
- Risks/study notes: enable/disable paths are mutex-serialized but create one debugfs file with `_unsafe`; support setup partially succeeds if first debugfs file is created and second fails; comments explicitly state priority changes do not require sched-domain rebuilds.

## `sources/bpf-next/arch/x86/kernel/jailhouse.c`
- Purpose: implements the x86 hypervisor descriptor and paravirt/platform initialization for Jailhouse non-root cells.
- Key symbols/config: `setup_data` parsing with versioned lengths `SETUP_DATA_V1_LEN`/`V2_LEN`; detection via `jailhouse_cpuid_base()` and `jailhouse_detect()`; platform hooks set in `jailhouse_init_platform()`; exported hypervisor descriptor `x86_hyper_jailhouse`.
- Dependencies/integration: consumes boot `setup_data`, early memremap, APIC/IOAPIC and MP-table registration helpers, PCI direct init, optional `CONFIG_SERIAL_8250` fixups, optional `CONFIG_X86_X2APIC`, and disables ACPI because non-root cells do not expose ACPI tables.
- Risks/study notes: strict version/length validation panics on unsupported setup data; restart is intentionally unsupported and halts; UART exposure depends on setup-data flags for v2+ and falls back to legacy IRQ assumptions for v1.

## `sources/bpf-next/arch/x86/kernel/jump_label.c`
- Purpose: x86 backend for static keys/jump labels, converting NOP sites to short/long jumps and back.
- Key symbols/config: `arch_jump_entry_size()`, `__jump_label_patch()`, `__jump_label_transform()`, `arch_jump_label_transform_queue()`, `arch_jump_label_transform_apply()`.
- Dependencies/integration: uses x86 instruction decode, `text_gen_insn()`, `x86_nops[]`, `text_poke_early()`, `smp_text_poke_single()`, and batch text-poke APIs guarded by `text_mutex`.
- Risks/study notes: code verifies expected bytes before patching and `BUG()`s on mismatch, treating unexpected text as corruption; boot path bypasses batching and RO-text constraints by using `text_poke_early()` while `system_state == SYSTEM_BOOTING`.

## `sources/bpf-next/arch/x86/kernel/kdebugfs.c`
- Purpose: creates x86-specific debugfs state, mainly raw boot parameters and boot `setup_data` inspection when `CONFIG_DEBUG_BOOT_PARAMS` is enabled.
- Key symbols/config: exported `arch_debugfs_dir`; `setup_data_read()`, `create_setup_data_nodes()`, `boot_params_kdebugfs_init()`, `arch_kdebugfs_init()` via `arch_initcall`.
- Dependencies/integration: walks `boot_params.hdr.setup_data`, handles `SETUP_INDIRECT`, uses `memremap()`/`memunmap()`, and publishes per-entry directories with `type` and `data`.
- Risks/study notes: setup-data node allocations are not individually freed on success because debugfs nodes keep the backing pointer; indirect entries with invalid nested indirect types are exposed as raw data rather than rejected.

## `sources/bpf-next/arch/x86/kernel/kexec-bzimage64.c`
- Purpose: file-based kexec loader for x86_64 bzImage kernels, including boot params construction, initrd/cmdline placement, EFI/DTB/IMA/KHO setup-data carryover, and purgatory register setup.
- Key symbols/config: probe/load/cleanup ops in `kexec_bzImage64_ops`; low-address constraints `MIN_*`; helpers `setup_cmdline()`, `setup_e820_entries()`, `setup_rng_seed()`, `setup_efi_state()`, `setup_dtb()`, `setup_ima_state()`, `setup_kho()`, `setup_boot_parameters()`, `bzImage64_probe()`, `bzImage64_load()`.
- Dependencies/integration: uses `kexec_add_buffer()`, purgatory symbol APIs, `boot_params`, EFI runtime map helpers, device tree carryover under `CONFIG_OF_FLATTREE`, crash dump helpers under `CONFIG_CRASH_DUMP`, and kexec handover/IMA config gates.
- Risks/study notes: multiple command-line length checks guard appended `elfcorehdr=` and `dmcryptkeys=` strings; bootparam buffer ownership is deferred through `bzimage64_data`; setup-data sizing is manual and offset-driven, so future appended metadata must keep those increments consistent.

## `sources/bpf-next/arch/x86/kernel/kgdb.c`
- Purpose: x86 KGDB architecture backend, including register mapping, breakpoint management, exception handling, and NMI-based CPU roundup.
- Key symbols/config: `dbg_reg_def[]`, `dbg_set_reg()`, `dbg_get_reg()`, `sleeping_thread_to_gdb_regs()`, hardware-breakpoint state `breakinfo[]`, `kgdb_arch_handle_exception()`, notifier/NMI registration in `kgdb_arch_init()`, breakpoint insertion/removal in `kgdb_arch_set_breakpoint()`/`kgdb_arch_remove_breakpoint()`, and `arch_kgdb_ops`.
- Dependencies/integration: tied to perf hw breakpoints, debug registers, die notifiers, NMI handlers, `text_poke_kgdb()`, and generic KGDB state such as `kgdb_active`, `kgdb_cpu_doing_single_step`, `kgdb_handle_exception()`.
- Risks/study notes: early-debug path programs DR registers directly; text patching is refused if `text_mutex` is held; stepping from kernel to user space is force-resumed; some loops hardcode `4` instead of `HBP_NUM`, worth checking against breakpoint count assumptions.

## `sources/bpf-next/arch/x86/kernel/kprobes/Makefile`
- Purpose: build selection for x86 kprobes pieces.
- Key symbols/config: `core.o` under `CONFIG_KPROBES`, `opt.o` under `CONFIG_OPTPROBES`, `ftrace.o` under `CONFIG_KPROBES_ON_FTRACE`.
- Dependencies/integration: mirrors the runtime split visible in the source files: core INT3/singlestep path, optimized jump detours, and ftrace-based probes.
- Risks/study notes: feature availability is entirely config-driven; reading the source requires tracking which compilation units are present for a given kernel config.

## `sources/bpf-next/arch/x86/kernel/kprobes/common.h`
- Purpose: shared x86 kprobes/optprobes declarations plus arch-specific register-save assembly strings used by out-of-line templates.
- Key symbols/config: `SAVE_REGS_STRING`, `RESTORE_REGS_STRING`, declarations for `can_boost()`, `recover_probed_instruction()`, `__copy_instruction()`, `synthesize_reljump()`, `synthesize_relcall()`, and optprobe hooks gated by `CONFIG_OPTPROBES`.
- Dependencies/integration: consumed by `core.c`, `opt.c`, and ftrace/assembly templates; uses x86 frame and instruction-decoder headers.
- Risks/study notes: the save/restore macros intentionally skip selected pt_regs slots and differ heavily between 32-bit and 64-bit layouts; optprobe helpers degrade to stubs when optimization is disabled.

## `sources/bpf-next/arch/x86/kernel/kprobes/core.c`
- Purpose: main x86 kprobes implementation for probe validation, copied-instruction setup, INT3 handling, instruction emulation, and singlestep/reentry flow.
- Key symbols/config: per-CPU `current_kprobe` and `kprobe_ctlblk`; boostability bitmap `twobyte_is_boostable`; `can_boost()`, `recover_probed_instruction()`, `can_probe()`, `arch_adjust_kprobe_addr()`, `__copy_instruction()`, `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `kprobe_int3_handler()`, `kprobe_fault_handler()`.
- Dependencies/integration: depends on text patching, insn decoder, ftrace locations, KGDB breakpoint coexistence, optprobe recovery hook, CFI trap avoidance, perf text-poke notifications, and special executable instruction-slot allocation.
- Risks/study notes: probe placement rejects exception-generating instructions and some CFI-related sequences; copied RIP-relative instructions are manually rewritten; boosted execution is disabled with preemption or post-handlers; reentry in kprobe paths outside the expected `.kprobes.text` flow escalates to `BUG()`.

## `sources/bpf-next/arch/x86/kernel/kprobes/ftrace.c`
- Purpose: ftrace-backed fast path for kprobes, bypassing INT3 when probes are attached at ftrace sites.
- Key symbols/config: `kprobe_ftrace_handler()` and `arch_prepare_kprobe_ftrace()`.
- Dependencies/integration: uses ftrace recursion lock helpers, `ftrace_get_regs()`, `get_kprobe()`, and normal kprobe pre/post handlers while emulating the expected INT3-style IP conventions.
- Risks/study notes: only emulates a minimal singlestep/post-handler path and assumes a 5-byte nop/mcount site; if a pre-handler redirects `regs->ip`, post-handler emulation is skipped.

## `sources/bpf-next/arch/x86/kernel/kprobes/opt.c`
- Purpose: x86 optprobes implementation, replacing INT3 probes with direct relative jumps into synthesized detour buffers.
- Key symbols/config: `__recover_optprobed_insn()`, the inline assembly detour template (`optprobe_template_*` symbols), `optimized_callback()`, `copy_optimized_instructions()`, `can_optimize()`, `arch_prepare_optimized_kprobe()`, `arch_optimize_kprobes()`, `arch_unoptimize_kprobe()`, `setup_detour_execution()`.
- Dependencies/integration: shares instruction-copy/boost logic with core kprobes, checks reservations from ftrace/alternatives/jump labels/static calls, allocates optinsn slots, and notifies perf text-poke consumers.
- Risks/study notes: optimization requires no jumps into the overwritten region and enough contiguous relocatable bytes for a 5-byte JMP; address distance to detour slot must fit signed 32-bit relative jump; optimized probes preserve overwritten bytes in `copied_insn` for recovery/unoptimization.

## `sources/bpf-next/arch/x86/kernel/ksysfs.c`
- Purpose: sysfs exposure of x86 boot parameters and linked `setup_data` records under `/sys/kernel/boot_params`.
- Key symbols/config: `version_show`, `boot_params_data_read`, `get_setup_data_paddr()`, `get_setup_data_size()`, `type_show()`, `setup_data_data_read()`, `create_setup_data_nodes()`, `boot_params_ksysfs_init()` via `arch_initcall`.
- Dependencies/integration: mirrors the debugfs functionality but through kobjects, attribute groups, and bin_attributes; traverses `boot_params.hdr.setup_data` and resolves `SETUP_INDIRECT`.
- Risks/study notes: `data_attr.size` is a single static `bin_attribute` field rewritten per node creation, so all nodes share one size descriptor at runtime; code compensates in read path with explicit bounds, but the sysfs reported size may be fragile for multiple nodes.

## `sources/bpf-next/arch/x86/kernel/kvm.c`
- Purpose: core x86 KVM guest/paravirt support: async PF, PV EOI, steal time, PV IPIs/TLB flush/yield, reboot/suspend hooks, SEV migration, spinlocks, and hypervisor registration.
- Key symbols/config: early params `no-kvmapf` and `no-steal-acc`; per-CPU `apf_reason`, `steal_time`, `kvm_apic_eoi`; async PF queueing via `kvm_async_pf_task_wait_schedule()` and `kvm_async_pf_task_wake()`; CPU lifecycle hooks `kvm_guest_cpu_init()`/`kvm_guest_cpu_offline()`; feature detection helpers; hypervisor descriptor `x86_hyper_kvm`.
- Dependencies/integration: extensive ties to KVM CPUID features/MSRs/hypercalls, APIC callbacks, syscore, CPU hotplug, cpuhp cpumasks, SEV/TDX memory-encryption paths, crash kernel hooks, haltpoll, and paravirt static keys.
- Risks/study notes: async PF path panics if host injects faults in IRQ-off or kernel mode; dummy wake tokens handle races between wakeup interrupt and fault handling; PV optimizations are selectively disabled for realtime hints, single-CPU guests, MWAIT presence, or missing steal-time support.

## `sources/bpf-next/arch/x86/kernel/kvmclock.c`
- Purpose: KVM paravirtual clocksource and sched_clock implementation, plus wallclock and per-CPU pvclock registration.
- Key symbols/config: early params `no-kvmclock` and `no-kvmclock-vsyscall`; decrypted/static `hv_clock_boot`, `wall_clock`, dynamic `hvclock_mem`; `kvm_clock_read()`, `kvm_sched_clock_read()`, `kvm_register_clock()`, `kvmclock_disable()`, `kvmclock_setup_percpu()`, `kvmclock_init()`.
- Dependencies/integration: uses KVM clocksource feature MSRs, pvclock helpers, VDSO/vclock selection, CPU hotplug setup, memory-decryption APIs for shared pages, and x86 platform calibration hooks.
- Risks/study notes: clock memory shared with hypervisor must be decrypted; VDSO pvcclock mode is enabled only when CPU0 data exists and TSC stability is advertised; if host exposes invariant TSC, KVM clocksource rating is lowered so native TSC can win.

## `sources/bpf-next/arch/x86/kernel/ldt.c`
- Purpose: manages per-mm Local Descriptor Tables, including `modify_ldt` syscall handling, PTI alias mapping, fork duplication, install/switch, and teardown.
- Key symbols/config: `load_mm_ldt()`, `switch_ldt()`, `alloc_ldt_struct()`, PTI helpers `map_ldt_struct()`/`unmap_ldt_struct()`, `install_ldt()`, `ldt_dup_context()`, `destroy_context_ldt()`, `write_ldt()`, `read_ldt()`, and `SYSCALL_DEFINE3(modify_ldt, ...)`.
- Dependencies/integration: interacts with mm context locks/semaphores, CPU TLB state, paravirt LDT alloc/free hooks, PTI page-table management, Xen PV detection, and x86 segment load helpers.
- Risks/study notes: lock ordering is documented at top; PTI uses two alias slots so old and new LDTs can coexist during cross-CPU switch; 16-bit segments are rejected when unsupported or on Xen PV; LDT updates replace the whole immutable `ldt_struct` rather than mutating in place.

## `sources/bpf-next/arch/x86/kernel/machine_kexec_32.c`
- Purpose: 32-bit machine-dependent kexec transition support, including temporary page tables and final relocation jump.
- Key symbols/config: `machine_kexec_prepare()`, `machine_kexec_cleanup()`, `machine_kexec()`, page-table alloc/free helpers, `machine_kexec_prepare_page_tables()`, and low-level `load_segments()`.
- Dependencies/integration: relies on control-code page, relocation stub `relocate_kernel`, ftrace save/restore, page attribute changes (`set_memory_x/nx`), and optional context preservation for `CONFIG_KEXEC_JUMP`.
- Risks/study notes: once `machine_kexec()` starts, no allocation/failure is allowed; IDT/GDT are invalidated before transfer; only minimal mappings are created for control page virtual/physical execution.

## `sources/bpf-next/arch/x86/kernel/machine_kexec_64.c`
- Purpose: 64-bit machine-dependent kexec support, including identity page tables, EFI/ACPI/MMIO mappings for next kernel, relocation handoff, and file-based purgatory relocation helpers.
- Key symbols/config: `init_pgtable()`, `init_transition_pgtable()`, `machine_kexec_prepare()`, `machine_kexec_cleanup()`, `machine_kexec()`, `arch_kexec_apply_relocations_add()`, crash-kernel protection helpers, and encryption-related post-alloc/pre-free hooks.
- Dependencies/integration: uses identity mapping builder `kernel_ident_mapping_init()`, EFI/ACPI resource walkers, memory-encryption state, CET disable, debug IDT preparation, file-based kexec loader table `kexec_file_loaders[]`, and crash-kernel resource controls.
- Risks/study notes: kexec is blocked on platforms with `X86_BUG_TDX_PW_MCE`; transition page must exist both ident-mapped and at its current virtual address; relocation logic validates ELF relocation overflow and undefined/common symbols; crash-kernel memory and dm-crypt keys are explicitly protected/unprotected.

## `sources/bpf-next/arch/x86/kernel/mmconf-fam10h_64.c`
- Purpose: detects and optionally enables AMD Family 10h MMCONFIG space when firmware/platform setup is insufficient.
- Key symbols/config: `fam10h_pci_mmconf_base`, probe table `pci_probes[]`, `get_fam10h_pci_mmconf_base()`, `fam10h_check_enable_mmcfg()`, DMI callback `set_check_enable_amd_mmconf()`, and `check_enable_amd_mmconf_dmi()`.
- Dependencies/integration: uses early PCI config reads, AMD MSRs for SYS_CFG/TOP_MEM2/MMIO_CONF_BASE, ACPI enable state, DMI system matching, and global `pci_probe` flags.
- Risks/study notes: placement logic avoids reserved HT address space and existing high-MMIO windows; code only trusts already-enabled MMCONFIG for certain bus-range cases; DMI hook merely turns on the later enablement path.

## `sources/bpf-next/arch/x86/kernel/module.c`
- Purpose: x86 module-loader backend for ELF relocation application and post-load patching/finalization.
- Key symbols/config: `apply_relocate()` for 32-bit, `apply_relocate_add()`/`clear_relocate_add()` for 64-bit, `module_finalize()`, and `module_arch_cleanup()`.
- Dependencies/integration: couples relocation writes to `memcpy` during early load or `text_poke` under `text_mutex` after formation; post-finalization applies fineIBT/retpolines/returns/call thunks/alternatives/ENDBR sealing/SMP lock alternatives/ORC unwind initialization.
- Risks/study notes: 64-bit relocation targets must be zero before apply and match expected values before clear; unsupported relocations or overflow fail load with explicit diagnostics; there is a special Clang stack-protector GOTPCREL workaround gated by compiler version/config.

## `sources/bpf-next/arch/x86/kernel/mpparse.c`
- Purpose: scans, validates, parses, and optionally rewrites Intel MP tables for SMP/APIC/IOAPIC configuration.
- Key symbols/config: `mpparse_find_mptable()`, `mpparse_parse_early_smp_config()`, `mpparse_parse_smp_config()`, `smp_read_mpc()`, `construct_default_ISA_mptable()`, `update_mp_table()`, early params `update_mptable` and `alloc_mptable`.
- Dependencies/integration: uses BIOS/EBDA scanning, early memremap, memblock reservation, LAPIC/IOAPIC and bus registration helpers, ACPI presence checks, ELCR fallback logic, and late init rewriting via stored `mp_irqs`.
- Risks/study notes: parser can fall back to default tables or ELCR-derived IRQ polarity/trigger when firmware data is missing; rewrite path can patch in place or allocate a new MP table block and repoint the MP floating pointer; many paths are BIOS-bug recovery code rather than clean steady-state logic.

## `sources/bpf-next/arch/x86/kernel/msr.c`
- Purpose: `/dev/cpu/*/msr` character driver for privileged user-space RDMSR/WRMSR access.
- Key symbols/config: file ops `msr_read`, `msr_write`, `msr_ioctl`, `msr_open`; hotplug-managed device creation via `cpuhp_setup_state`; module param `allow_writes` with `on`/`off`/`default`.
- Dependencies/integration: requires `CAP_SYS_RAWIO`, checks CPU online/MSR feature, consults lockdown via `security_locked_down(LOCKDOWN_MSR)`, uses `rdmsr_safe_on_cpu()`/`wrmsr_safe_on_cpu()` and register-array ioctls.
- Risks/study notes: writes taint kernel with `TAINT_CPU_OUT_OF_SPEC`; default write policy only rate-limits a warning and still allows the write; read/write ABI requires 8-byte chunks and uses file offset as MSR number.
