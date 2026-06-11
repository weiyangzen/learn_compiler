## `sources/bpf-next/arch/riscv/kernel/probes/simulate-insn.c`
Implements software simulation for a small set of RISC-V instructions used by kprobes/uprobes when executing the original instruction in-place is undesirable. Core helpers `rv_insn_reg_get_val()` and `rv_insn_reg_set_val()` map decoded register indices onto `struct pt_regs`, with architectural `x0` hardwired to zero.

Important symbols are the `simulate_*` entry points: `simulate_jal`, `simulate_jalr`, `simulate_auipc`, `simulate_branch`, and compressed forms `simulate_c_j`, `simulate_c_jr`, `simulate_c_jalr`, `simulate_c_bnez`, `simulate_c_beqz`. They depend on decode macros from `decode-insn.h` and instruction-pointer helpers from the kernel register API. Integration role is as the handler target selected by probe decode logic. Main risk is correctness drift versus ISA semantics: compressed instruction sizes differ (`+2` vs `+4`), signed vs unsigned branch comparisons matter, and register layout assumptions rely on `pt_regs` fields being addressable as a linear GPR array.

Study note: `simulate_c_jr_jalr()` does not clear bit 0 of the target like `simulate_jalr()` does; that may be intentional for compressed semantics in this codepath, but it is worth verifying against the ISA and probe expectations.

## `sources/bpf-next/arch/riscv/kernel/probes/simulate-insn.h`
Header for probe instruction simulation. It declares the simulation entry points and defines two decode-time macros: `RISCV_INSN_REJECTED` to reject unsupported instructions and `RISCV_INSN_SET_SIMULATE` to bind `api->handler = simulate_<name>` and return `INSN_GOOD_NO_SLOT`.

Dependencies are `asm/insn.h` for instruction classifiers like `riscv_insn_is_*`. Integration role is glue between decode logic and runtime handlers in `simulate-insn.c`. Risk is macro coupling: callers must provide `api` and return enum constants matching this header’s assumptions.

## `sources/bpf-next/arch/riscv/kernel/probes/uprobes.c`
RISC-V uprobe backend: classifies software breakpoints, analyzes probed instructions, manages execute-out-of-line state, and handles simulated single-step flow. `is_swbp_insn()` is conditional on `CONFIG_RISCV_ISA_C` because the trap encoding width changes with compressed ISA support; `is_trap_insn()` accepts both `ebreak` and `c.ebreak`.

Key path is `arch_uprobe_analyze_insn()`, which reads the original opcode, computes `insn_size` with `GET_INSN_LENGTH`, and delegates classification to `riscv_probe_decode_insn()`. `arch_uprobe_pre_xol()` / `post_xol()` save and restore `current->thread.bad_cause`, set a sentinel `UPROBE_TRAP_NR`, and move the PC to/from the XOL slot. `arch_uprobe_skip_sstep()` uses `auprobe->api.handler` for simulated instructions. `arch_uprobe_copy_ixol()` copies the probed instruction and appends `__BUG_INSN_32` to emulate a single-step trap.

Integration role is the arch-specific implementation behind generic uprobes. Risks are trap-cause bookkeeping and instruction-size correctness; stale `bad_cause` state would confuse later exception handling. The slot-copy path also depends on icache flushing after patching executable memory.

## `sources/bpf-next/arch/riscv/kernel/process.c`
Mixed process/thread lifecycle code for RISC-V: idle entry, register dumping, ELF compat detection, thread start setup, fork/clone state copying, vector/FPU/shadow-stack cleanup, and tagged-address ABI control. It is a central architecture process-management file.

Important runtime entry points include `arch_cpu_idle()`, `start_thread()`, `flush_thread()`, `arch_dup_task_struct()`, `copy_thread()`, and `arch_release_task_struct()`. `start_thread()` initializes privilege/status bits, optionally restores initial FP state, resets user CFI state, and selects `SR_UXL_32`/`SR_UXL_64` on 64-bit builds. `copy_thread()` splits kernel-thread and user-thread setup, integrates shadow-stack allocation via `shstk_alloc_thread_stack()`, disables vector status in copied regs, allocates vector context if needed, and sets the return trampoline to `ret_from_fork_*_asm`.

The `CONFIG_RISCV_ISA_SUPM` block implements tagged address ABI control via `set_tagged_addr_ctrl()` / `get_tagged_addr_ctrl()`, sysctl `abi/tagged_addr_disabled`, supported PMLEN probing in `tagged_addr_init()`, and an mm-level lock bit `MM_CONTEXT_LOCK_PMLEN`. Risks center on feature gating and multi-threaded mm consistency: enabling pointer masking is rejected for compat threads and for shared mm contexts already locked to another PMLEN.

Study note: `__show_regs()` prints symbolized `epc`/`ra` first for kernel mode, then raw register values, including shadow-stack pointer via `get_active_shstk(current)`.

## `sources/bpf-next/arch/riscv/kernel/ptrace.c`
Implements RISC-V ptrace regset support for general registers, floating-point state, vector state, tagged-address control, and user CFI state. It also exposes register-offset lookup helpers and kernel-stack inspection helpers.

Key regset handlers are `riscv_gpr_get/set`, `riscv_fpr_get/set`, `riscv_vr_get/set/active`, `tagged_addr_ctrl_get/set`, and `riscv_cfi_get/set`, all assembled into `riscv_user_regset[]`. Vector handling is the most complex: it validates `vtype`, `vl`, `vcsr`, and `vlenb` in `invalid_ptrace_v_csr()` before accepting register writes, and only exposes the regset when vector state is active. `update_regset_vector_info()` patches the vector regset element count after runtime VLEN sizing.

Compat support is limited to GPR/FPR regsets via `compat_riscv_user_regset[]`. Integration role is with generic ptrace/core dump infrastructure through `task_user_regset_view()`. Risks are ABI exactness and partial-copy semantics; user regset code must preserve layout and reject reserved/invalid vector encodings to avoid corrupting task state.

## `sources/bpf-next/arch/riscv/kernel/reset.c`
Minimal machine reset/poweroff backend. `machine_restart()` delegates to `do_kernel_restart()` then spins forever, while `machine_halt()` and `machine_power_off()` call `do_kernel_power_off()` and fall back to `default_power_off()`.

`pm_power_off` is exported for platform code. Integration role is arch-level fallback when firmware/platform reset handlers are registered elsewhere. Risk is intentionally crude fallback semantics: if no lower layer powers off the machine, execution loops in `wait_for_interrupt()` forever.

## `sources/bpf-next/arch/riscv/kernel/return_address.c`
Implements `return_address(level)` using the generic RISC-V stack walker. It defines `save_return_addr()` callback that decrements a logical level counter and captures the PC once the desired frame is reached.

The function adds `3` to the requested level before walking, which compensates for internal helper frames. It is exported GPL-only and marked `NOKPROBE_SYMBOL` along with the callback to keep kprobes away from stack-unwind internals. Risk is tight dependence on current unwinder conventions; the `+3` skip count is implementation-sensitive.

## `sources/bpf-next/arch/riscv/kernel/riscv_ksyms.c`
Exports low-level memory routines for modules: `memset`, `memcpy`, `memmove` and their `__mem*` variants. There is no logic beyond symbol export.

Integration role is module ABI surface for assembly/runtime helpers. Risk is negligible here; the real dependency is that module code may rely on these symbols remaining exported.

## `sources/bpf-next/arch/riscv/kernel/sbi-ipi.c`
Provides an SBI-backed IPI provider when no arch virtual IPI range already exists. It multiplexes several logical IPIs over one hardware/software interrupt line.

Key flow: `sbi_ipi_init()` finds the INTC irqdomain, maps `RV_IRQ_SOFT`, creates muxed IPIs with `ipi_mux_create(BITS_PER_BYTE, sbi_send_ipi)`, installs chained handler `sbi_ipi_handle()`, and registers CPU hotplug startup callback `sbi_ipi_starting_cpu()`. `riscv_sbi_for_rfence` is a static key enabled once the SBI IPI extension is used, allowing RFENCE codepaths to avoid extra interrupt context switches.

Dependencies include irqdomain, irqchip chained handlers, SBI send-IPI support, and generic IPI muxing. Risk points are init-order assumptions and the fixed mux width of `BITS_PER_BYTE`.

## `sources/bpf-next/arch/riscv/kernel/sbi.c`
Main SBI layer: version probing, extension discovery, wrapper selection for timer/IPI/RFENCE, debug console support, firmware feature setting (FWFT), remote fence helpers, and poweroff/reboot integration.

The file keeps function pointers `__sbi_set_timer`, `__sbi_send_ipi`, and `__sbi_rfence`, switching them at boot between v0.1 and v0.2+ implementations in `sbi_init()`. v0.1 uses hart masks packed into `unsigned long`, explicitly warning that hart IDs above `BITS_PER_LONG` are not supported. v0.2 RFENCE code batches contiguous hart ranges into `(hbase,hmask)` tuples via `__sbi_rfence_v02()`. System reset support comes from `SBI_EXT_SRST`; debug console from `SBI_EXT_DBCN`; FWFT support from `SBI_EXT_FWFT`.

Integration role is foundational: timers, SMP IPIs, TLB shootdown, suspend, reboot, console, and feature negotiation all build on it. Risks include version-dependent behavior, hartmask limitations under v0.1, and physical-address assumptions in debug-console read/write, which clip requests to a single page.

## `sources/bpf-next/arch/riscv/kernel/sbi_ecall.c`
Contains the low-level SBI ecall wrappers. `__sbi_base_ecall()` issues base-extension queries and maps SBI errors into Linux errno space; `__sbi_ecall()` is the raw inline-assembly path that loads arguments into `a0`-`a7`, executes `ecall`, and returns `struct sbiret`.

It also emits tracepoints around each SBI call with `trace_sbi_call()` and `trace_sbi_return()`. Integration role is the single ABI crossing point to supervisor firmware. Risk is entirely ABI-sensitive: register ordering, clobber rules, and tracing hooks must remain exact.

## `sources/bpf-next/arch/riscv/kernel/setup.c`
Primary architecture setup flow. It parses the DTB, initializes `init_mm`, early ioremap, SBI, ACPI/EFI, paging, mem/resources, SMP topology, ISA capabilities, alternatives, runtime signal environment, and spinlock mode selection.

Important boot-state symbols include `hart_lottery`, `boot_cpu_hartid`, the kernel image resource descriptors, and `standard_resources`. `init_resources()` builds the `/proc/iomem` tree from memblock memory/reserved regions plus kernel segments, while `reserve_memblock_reserved_regions()` later splits standard RAM resources around reserved ranges. `riscv_spinlock_init()` chooses ticket vs queued spinlocks based on config and ISA extensions (`Zabha`, `Zacas`, `Ziccrse`), using static key `qspinlock_key`.

Integration role is arch boot orchestration. Risks are resource-tree consistency and init sequencing: errors in resource insertion cause a full child-resource release fallback, and features like ACPI vs DT, KASAN, SMP, and ZBB fast-paths are all conditioned here.

## `sources/bpf-next/arch/riscv/kernel/signal.c`
Implements signal frame construction/restoration for native RISC-V, including optional FP, vector, and user-CFI/shadow-stack context blocks. It also contains syscall-restart logic and exported minimum alternate-stack sizing computation.

Core data structure is `struct rt_sigframe`, whose `ucontext` embeds `sigcontext` plus extension headers. `setup_sigcontext()` writes GPRs, FP state, then iterates `arch_ext_list[]` containing `RISCV_V_MAGIC` and `RISCV_ZICFISS_MAGIC` save callbacks. `restore_sigcontext()` parses extension headers until `END_MAGIC`, validating sizes against `riscv_v_sc_size` and `riscv_zicfiss_sc_size`. `setup_rt_frame()` points `regs->ra` at the VDSO `rt_sigreturn` trampoline under MMU builds and mirrors `ra` into `t0` when shadow stack is enabled.

Integration role is between generic signal delivery and RISC-V register/extension state. Main risks are strict user ABI layout and extension parsing robustness: bad reserved words, wrong header sizes, or malformed shadow-stack restore tokens all force failure and eventual `SIGSEGV`.

## `sources/bpf-next/arch/riscv/kernel/smp.c`
Implements SMP IPI plumbing and several arch SMP hooks. It defines logical IPI types, requests per-CPU IRQs for them, routes events to scheduler/call-function/stop/crash-stop/irq-work/timer/backtrace/kgdb handlers, and tracks hart ID mappings.

Important globals are `__cpuid_to_hartid_map`, `ipi_virq_base`, `nr_ipi`, and `ipi_desc[]`. `riscv_ipi_set_virq_range()` installs handlers over a virq range and immediately enables IPIs on the boot CPU. `smp_send_stop()` and `crash_smp_send_stop()` broadcast stop IPIs and poll for completion with 1-second busy waits. `arch_trigger_cpumask_backtrace()` wraps the generic NMI backtrace infrastructure with a RISC-V IPI sender.

Integration role is the CPU-to-CPU interrupt layer used by scheduling, TLB work, broadcast timers, crash handling, and debugger hooks. Risk points are virq-range initialization ordering and crash-stop timeout behavior.

## `sources/bpf-next/arch/riscv/kernel/smpboot.c`
Handles CPU enumeration and secondary CPU bring-up. It parses CPU topology from ACPI MADT RINTC entries or device tree CPU nodes, fills `cpuid_to_hartid_map`, marks possible/present CPUs, and starts secondary harts through `cpu_ops`.

`setup_smp()` selects `cpu_set_ops()`, parses firmware CPU descriptions, and marks CPUs possible. Secondary start paths are `__cpu_up()` or `arch_cpuhp_kick_ap_alive()` depending on `CONFIG_HOTPLUG_PARALLEL`. `smp_callin()` is the C entry for secondaries: it validates vector VLEN homogeneity early, grabs `init_mm`, syncs CPU hotplug state, enables IPIs, marks the CPU online, flushes local icache/TLB, and drops into `cpu_startup_entry()`.

Integration role is between firmware CPU discovery and the generic hotplug/scheduler stack. Risks include dependence on `riscv_v_setup_vsize()` for SMP vector compatibility and hard `BUG_ON` when the boot CPU is not discovered in firmware data.

## `sources/bpf-next/arch/riscv/kernel/soc.c`
Very early SoC hook dispatcher. `soc_early_init()` walks the linker-collected `__soc_early_init_table`, matches the root DT compatible string against each `of_device_id`, and calls the associated early init function.

It runs before normal DT parsing and before device-driver init. Integration role is narrowly scoped platform-specific bring-up. Risk is that it assumes a valid `dtb_early_va` and only checks the root node compatibility.

## `sources/bpf-next/arch/riscv/kernel/stacktrace.c`
Implements kernel and user stack walking. There are two unwind strategies: frame-pointer-based walking under `CONFIG_FRAME_POINTER`, and a looser stack scan otherwise.

Key exported pieces are `walk_stackframe()`, `dump_backtrace()`, `show_stack()`, `__get_wchan()`, `arch_stack_walk()`, and `arch_stack_walk_user()`. The frame-pointer unwinder validates `fp` with `fp_is_valid()`, reads saved `fp`/`ra` pairs from `struct stackframe`, adjusts ftrace graph return addresses, and recognizes exception-return frames via the `handle_exception` / `ret_from_exception_end` range. User unwinding uses `unwind_user_frame()` with `access_ok()` and inatomic copy.

Integration role is for oops reporting, scheduler wait-channel lookup, `return_address()`, and generic stacktrace consumers. Risks are unwind fragility without frame pointers and the special-case exception-frame logic.

## `sources/bpf-next/arch/riscv/kernel/suspend.c`
Architecture CPU-suspend support and SBI suspend integration. `suspend_save_csrs()` / `suspend_restore_csrs()` preserve machine state not handled by the assembly save/restore path, including `ENVCFG`, trap CSRs, timer compare CSRs, and `SATP`.

`cpu_suspend()` is the core wrapper: it saves CSRs, pauses function-graph tracing, invokes `__cpu_suspend_enter()`, calls a provided finisher if the save path returns nonzero, then restores tracing and CSRs. With `CONFIG_RISCV_SBI`, the file also wires system suspend (`SBI_EXT_SUSP`) into `platform_suspend_ops`, and hart suspend (`SBI_EXT_HSM_HART_SUSPEND`) into `riscv_sbi_hart_suspend()`.

Integration role is between generic suspend and the assembly entry code plus SBI firmware. Risks include the split save/restore contract between C and assembly and version/extension checks for SBI suspend support.

## `sources/bpf-next/arch/riscv/kernel/suspend_entry.S`
Assembly half of CPU suspend/resume. `__cpu_suspend_enter` stores most GPRs plus EPC/STATUS/TVAL/CAUSE into a `suspend_context`, intentionally excluding caller-saved temporaries and `a0`. It returns `1` to C so the finisher path runs.

`__cpu_resume_enter` reloads `gp`, optionally reenables the MMU via `relocate_enable_mmu`, repoints `a0` at the saved context, invokes macros `suspend_restore_csrs` and `suspend_restore_regs`, then returns `0`. Integration role is exact architectural context preservation across low-power transitions. Risk is strict dependence on matching offsets/macros from `asm-offsets.h` and `assembler.h`.

## `sources/bpf-next/arch/riscv/kernel/sys_hwprobe.c`
Implements the `riscv_hwprobe` syscall and its VDSO data-precompute backend. It exposes homogeneous CPU capabilities, performance characteristics, block sizes, timebase frequency, address-space limits, and vendor extension bitmaps.

Capability synthesis is split across helpers like `hwprobe_arch_id()`, `hwprobe_isa_ext0()`, `hwprobe_isa_ext1()`, `hwprobe_misaligned()`, `hwprobe_vec_misaligned()`, and vendor-specific `hwprobe_isa_vendor_ext_*`. The common rule is intersection across the requested CPU mask: a feature is only reported if no CPU in the mask is missing it. `hwprobe_get_values()` handles value queries; `hwprobe_get_cpus()` filters a caller-supplied mask down to CPUs satisfying all requested key/value pairs.

Under MMU builds, the file precomputes “all CPUs” answers into `vdso_k_arch_data` via `complete_hwprobe_vdso_data()`, synchronized with `pending_boot_probes` and `boot_probes_done`. Risks are ABI evolution and mask semantics: unknown keys are intentionally downgraded to `key = -1`, not treated as fatal.

## `sources/bpf-next/arch/riscv/kernel/sys_riscv.c`
Contains RISC-V-specific syscalls: `mmap`/`mmap2` wrappers, instruction-cache flush, and the default not-implemented syscall target. `riscv_sys_mmap()` validates sub-page offsets and forces `PROT_READ` when `PROT_WRITE` is set without it, to avoid selecting shadow-stack-only protection encodings from `protection_map[VM_WRITE]`.

`riscv_flush_icache` validates flags against `SYS_RISCV_FLUSH_ICACHE_ALL` and delegates to `flush_icache_mm()`, with a local/all-threads choice. Integration role is arch syscall ABI support, with `__riscv_sys_ni_syscall()` filling the syscall table default. Risk is subtle ABI policy in the mmap wrapper; userspace-visible permissions are adjusted here.

## `sources/bpf-next/arch/riscv/kernel/syscall_table.c`
Builds the RISC-V syscall dispatch table. It first declares all `__riscv_<call>` entry points using `asm/syscall_table.h`, then initializes `sys_call_table[]` with `__riscv_sys_ni_syscall` defaults and per-number overrides from the same header.

Integration role is pure syscall ABI plumbing. Risk is low, but correctness depends on the generated `asm/syscall_table.h` contents matching the arch syscall wrappers.

## `sources/bpf-next/arch/riscv/kernel/tests/Kconfig.debug`
Kconfig menu for RISC-V kernel runtime tests. It defines assembler capability probe `AS_HAS_ULEB128`, a parent menu `RUNTIME_KERNEL_TESTING_MENU`, and two KUnit test configs: `RISCV_MODULE_LINKING_KUNIT` and `RISCV_KPROBES_KUNIT`.

Dependencies are explicit: KUnit, and for kprobes tests additionally `KPROBES`. Integration role is build-time enablement of arch self-tests. Study note: the help text shows these are intended for kernel developers and boot-time TAP output, not production builds.

## `sources/bpf-next/arch/riscv/kernel/tests/Makefile`
Top-level Makefile for RISC-V kernel tests. It conditionally descends into `module_test/` and `kprobes/` based on the two Kconfig symbols.

Integration role is build orchestration only. No logic risk beyond config wiring.

## `sources/bpf-next/arch/riscv/kernel/tests/kprobes/Makefile`
Build rules for the kprobes KUnit module. It creates `kprobes_riscv_kunit.o` from `test-kprobes.o` and `test-kprobes-asm.o`.

Integration role is straightforward module composition. The split C/assembly layout mirrors the test strategy: assembly generates probe targets, C drives registration and assertions.

## `sources/bpf-next/arch/riscv/kernel/tests/kprobes/test-kprobes-asm.S`
Assembly probe-target corpus for the KUnit kprobes test. It defines functions exercising arithmetic, direct jumps, indirect jumps, `auipc`, conditional branches, and compressed control-flow instructions when `CONFIG_RISCV_ISA_C` is enabled.

Each function is structured so correct execution returns `KPROBE_TEST_MAGIC`; probe insertion points are exposed as labels collected into `test_kprobes_addresses`, while function entry points are collected into `test_kprobes_functions`. `.option norvc` is used around some instructions to force 32-bit encodings where the test wants exact opcode forms. Integration role is as a controlled ISA surface for validating the simulator/decoder in the kprobes backend.

Risk/study note: the rodata arrays are ABI-like test fixtures; their order must stay aligned with the C test expectations.

## `sources/bpf-next/arch/riscv/kernel/tests/kprobes/test-kprobes.c`
KUnit driver for the RISC-V kprobes test. It counts entries in `test_kprobes_addresses`, allocates a matching `struct kprobe` array, registers a dummy pre-handler on each address, then executes every function in `test_kprobes_functions` and expects `KPROBE_TEST_MAGIC`.

Key symbols are `kprobe_dummy_handler()`, `test_kprobe_riscv()`, and the `kprobes_riscv` suite definition. Integration role is runtime validation that probe insertion does not change control-flow semantics for the covered instructions. Risk is limited coverage: only the visible instruction forms are tested.

## `sources/bpf-next/arch/riscv/kernel/tests/kprobes/test-kprobes.h`
Shared constants and extern declarations for the kprobes KUnit test. Defines the expected magic value and split upper/lower parts used by the assembly helpers.

Integration role is the contract between test assembly and C. Risk is low; any change in magic constants must be coordinated across both.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/Makefile`
Builds the runtime module-linking test module `test_module_linking.o`. It groups relocation tests into `test_sub*`, `test_set*`, optional `test_uleb128.o` behind `CONFIG_AS_HAS_ULEB128`, and the KUnit entry file.

Integration role is toolchain/linker-relocation coverage for loadable modules. Study note: the object list is deliberately relocation-centric, not feature-centric.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_module_linking_main.c`
KUnit entrypoint for relocation/linking tests. It declares external assembly helpers for SET/SUB/ULEB relocation forms and verifies each returns zero after internal self-checks.

Important functions are `run_test_set()`, `run_test_sub()`, and `run_test_uleb()`; all use `CHECK_EQ` over the helper return values. Integration role is light: the interesting relocation semantics live in the assembly sources. Risk is mainly that failures only report numeric mismatch, so diagnosing which relocation encoding failed may require reading the corresponding assembly.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set16.S`
Assembler test for `R_RISCV_SET16`. It loads the relocated word at label `set16`, computes the low 16 bits of the label address using shifts, subtracts the two, and returns zero on success.

Integration role is linker relocation validation for a module context. The `CONFIG_32BIT`/64-bit shifts reflect different address widths while isolating the low 16 bits.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set32.S`
Assembler test for `R_RISCV_SET32`. It loads the relocated word at `set32`, compares it against the low 32 bits of the label address, and returns zero if the linker populated the relocation correctly.

On 64-bit, it masks the computed address down via `slli/srli`. Integration role is the 32-bit relocation variant coverage.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set6.S`
Assembler test for `R_RISCV_SET6`. It checks that the relocated word carries the low 6 bits of the referenced address.

The shifts differ by XLEN to keep only the least significant six bits. Integration role is niche relocation/toolchain validation, useful because short-field relocations are easy to mishandle.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set8.S`
Assembler test for `R_RISCV_SET8`, analogous to the SET6/SET16/SET32 tests but for the low 8 bits. It returns zero when the relocation matches the label address fragment.

This is another narrow module-linking ABI/toolchain check.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub16.S`
Assembler test for paired `R_RISCV_ADD16` / `R_RISCV_SUB16`. It defines `first` and `second` labels 32 bytes apart, emits both relocations against `sub16`, loads the resulting halfword, subtracts 32, and expects zero.

Integration role is validating linker support for computed-difference relocations in 16-bit fields. The same pattern recurs across other widths.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub32.S`
Equivalent test for `R_RISCV_ADD32` / `R_RISCV_SUB32`. It expects the relocated word to encode the 32-byte distance between `second` and `first`.

This covers full-word difference relocations in modules.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub6.S`
Tests `R_RISCV_SET6` combined with `R_RISCV_SUB6` over an 8-bit storage slot. It loads a byte, subtracts 32, and expects zero.

This is a narrower-field relocation case and therefore more toolchain-sensitive.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub64.S`
Tests `R_RISCV_ADD64` / `R_RISCV_SUB64`. It loads a 64-bit relocated value on 64-bit, or just the low word on 32-bit, subtracts 32, and expects zero.

Integration role is 64-bit difference relocation coverage, relevant for module linker correctness across XLENs.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub8.S`
Tests `R_RISCV_ADD8` / `R_RISCV_SUB8` using an 8-bit storage location. Like the other SUB tests, success means the relocated byte equals the 32-byte label distance.

Small-field relocation handling is the main study target here.

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_uleb128.S`
Assembler test for `R_RISCV_SET_ULEB128` / `R_RISCV_SUB_ULEB128`, guarded by assembler capability. It validates both a small delta (`127`) and a larger delta (`0x07e8`) by subtracting the expected difference from relocated words and returning zero.

Integration role is toolchain feature coverage for ULEB128 relocation support. Risk is external: availability depends on assembler support, as probed in Kconfig.

## `sources/bpf-next/arch/riscv/kernel/time.c`
Initializes the arch timebase and timer framework. It reads `timebase-frequency` from DT or `RHCT` from ACPI, sets `riscv_timebase`, derives `lpj_fine`, probes timers, enables hrtimer broadcast, and initializes paravirtual time.

Dependencies are firmware tables, clocksource/clockchip core, SBI timers indirectly, and `pv_time_init()`. Integration role is foundational timing setup for the arch. Risk is boot-fatal if firmware omits the required DT/ACPI timebase data.

## `sources/bpf-next/arch/riscv/kernel/traps.c`
Primary exception/trap handling for RISC-V. It covers synchronous faults, breakpoints, syscalls, software-check/CFI violations, page faults, IRQ entry, BUG validation, and overflow-stack panic handling.

Key flows include `die()`, `do_trap_error()`, macro-generated simple trap handlers, `do_trap_insn_illegal()` with vector first-use recovery, misaligned trap delegation via `handle_misaligned_*`, `handle_break()` bridging kprobes/uprobes/KGDB/BUG/CFI, and `do_trap_ecall_u()` for syscall entry. `handle_user_cfi_violation()` interprets `CSR_TVAL` codes `2` and `3` as forward/backward CFI violations and uses `SEGV_CPERR`.

Integration role is central arch exception dispatch. Risks are high because this code coordinates generic entry/exit accounting, signal delivery, probe machinery, bug handling, and CFI. Study note: breakpoint handling explicitly gives probe handlers first priority before BUG/CFI paths.

## `sources/bpf-next/arch/riscv/kernel/traps_misaligned.c`
Software emulation and capability detection for misaligned loads/stores, including optional vector probing. It decodes the faulting instruction, reads/writes the misaligned data bytewise, and synthesizes the architecturally correct destination register result where supported.

Important helpers are `get_insn()`, `handle_scalar_misaligned_load()`, `handle_scalar_misaligned_store()`, `handle_vector_misaligned_load()`, and CPU capability probes like `check_unaligned_access_emulated_all_cpus()` and `cpu_online_unaligned_access_init()`. It tracks runtime properties in per-CPU variables `misaligned_access_speed` and `vector_misaligned_access`, and can request firmware delegation via `SBI_FWFT_MISALIGNED_EXC_DELEG`.

Integration role spans trap handling, hwprobe reporting, PR_UNALIGN support, and CPU hotplug. Risks are decoder completeness and register semantics, especially for compressed and FP instructions; unsupported forms must cleanly fall back to faulting behavior.

## `sources/bpf-next/arch/riscv/kernel/unaligned_access_speed.c`
Measures and classifies scalar/vector misaligned access performance, feeding hwprobe results and static-branch tuning. It benchmarks word-based copies against byte-based copies over intentionally misaligned buffers and records per-CPU speed classes.

Key pieces are `measure_cycles()`, `compare_unaligned_access()`, boot-time checks `check_unaligned_access_speed_all_cpus()` / `vec_check_unaligned_access_speed_all_cpus()`, per-CPU state vars, and static key `fast_unaligned_access_speed_key`. Command-line overrides `unaligned_scalar_speed=` and `unaligned_vector_speed=` can force classifications. CPU hotplug hooks reuse prior measurements or measure new CPUs on demand.

Integration role is optimization and ABI reporting rather than correctness. Risks are benchmark sensitivity and heterogeneity handling: mixed fast/slow systems disable the fast static branch, and vector probing is asynchronous via a kthread plus hwprobe completion synchronization.

## `sources/bpf-next/arch/riscv/kernel/usercfi.c`
Implements user-facing CFI/shadow-stack control and the `map_shadow_stack` syscall. It manages per-task flags for backward-edge shadow stacks and forward-edge landing-pad enforcement, allocates/frees user shadow stacks, saves/restores shadow-stack tokens, and exposes prctl-style control helpers.

Important symbols include `is_shstk_enabled()`, `set_shstk_status()`, `set_indir_lp_status()`, `save_user_shstk()`, `restore_user_shstk()`, `allocate_shadow_stack()`, `shstk_alloc_thread_stack()`, `shstk_release()`, and the arch prctl helpers for querying/enabling/locking both features. `amo_user_shstk()` uses the `ssamoswap.d` instruction under `zicfiss` to safely manipulate shadow-stack memory; restore tokens are built from the shadow-stack address itself.

Integration role is with clone/exec/fork paths, signal save/restore, ptrace regsets, trap handling, and VDSO selection. Risks are ABI/security-sensitive: incorrect token logic or envcfg updates would weaken CFI guarantees. Study note: `set_shstk_status()` and `set_indir_lp_status()` directly write `CSR_ENVCFG`, not just cached thread state.

## `sources/bpf-next/arch/riscv/kernel/vdso.c`
Maps the RISC-V VDSO into user processes and selects between normal and CFI-built images. It builds a page list over the embedded VDSO ELF image, installs the VVAR mapping, then installs the executable special mapping and stores its base in `mm->context.vdso`.

Core pieces are `struct __vdso_info`, `__vdso_init()`, `vdso_init()`, and `__setup_additional_pages()`. Under `CONFIG_RISCV_USER_CFI`, `vdso_init()` switches to `vdso_cfi_start/end` when `RISCV_ISA_EXT_ZIMOP` is available. Compat builds get a separate `compat_vdso_info`.

Integration role is userspace ABI delivery for fast syscalls/helpers. Risk is mapping/layout correctness: VVAR size must match `VDSO_NR_PAGES`, and the CFI image selection depends on runtime ISA availability.

## `sources/bpf-next/arch/riscv/kernel/vdso/Makefile`
Build recipe for the RISC-V VDSO shared object. It defines exported symbols, compiler/linker flags, optional CFI build modifiers, object lists, linker script generation, symbol-offset extraction, and stripping/check rules.

Important knobs are `vdso-syms`, `VDSO_CFI_BUILD`, `CFI_MARCH`, `CFI_FULL`, `vdso_offsets`, and the `vdsold_and_check` rule that only exports `__vdso_*` symbols. Integration role is ABI/tooling-critical build plumbing. Risk is that symbol/export list changes directly affect userspace-visible VDSO ABI.

## `sources/bpf-next/arch/riscv/kernel/vdso/flush_icache.S`
VDSO wrapper for instruction-cache flush. On SMP it issues `ecall` to `__NR_riscv_flush_icache`; on non-SMP it performs a local `fence.i` and returns zero.

It uses `vdso_lpad`, so the VDSO build expects landing-pad annotations for CFI-capable images. Integration role is a cheap userspace entrypoint for an arch-specific syscall. Risk is intentionally limited optimization: range parameters are ignored in the local path just like the syscall.

## `sources/bpf-next/arch/riscv/kernel/vdso/gen_vdso_offsets.sh`
Shell helper that converts `nm` output into preprocessor `#define __vdso_*_offset` lines, optionally suffixing names for CFI builds. It uses a strict sed pattern over symbol lines.

Integration role is build tooling for generated offsets headers. Risk is regex brittleness if `nm` output format changes.

## `sources/bpf-next/arch/riscv/kernel/vdso/getcpu.S`
VDSO `getcpu` wrapper. It simply performs an `ecall` to `__NR_getcpu` and returns.

There is no fast-path CPU-local computation here. Integration role is VDSO ABI presence rather than performance.

## `sources/bpf-next/arch/riscv/kernel/vdso/getrandom.c`
Thin C wrapper exposing `__vdso_getrandom()` and delegating to `__cvdso_getrandom()`. It exists only when `CONFIG_VDSO_GETRANDOM` is enabled through build rules.

Integration role is VDSO userspace ABI. Risk is negligible in this file; the heavy lifting is elsewhere.

## `sources/bpf-next/arch/riscv/kernel/vdso/hwprobe.c`
VDSO-side `riscv_hwprobe` acceleration. It can answer “all CPUs” queries and homogeneous-CPU `WHICH_CPUS` queries from cached VVAR data, otherwise it falls back to the syscall symbol `riscv_hwprobe`.

Key helpers are `riscv_vdso_get_values()` and `riscv_vdso_get_cpus()`. They rely on `vdso_u_arch_data.ready`, `homogeneous_cpus`, and `all_cpu_hwprobe_values[]`. Unknown keys are normalized to `key = -1, value = 0`, matching syscall behavior.

Integration role is a fast userspace ABI path tied directly to `sys_hwprobe.c`’s boot-time cache fill. Risk is consistency: VDSO and syscall semantics must stay aligned for valid/invalid keys and mask behavior.

## `sources/bpf-next/arch/riscv/kernel/vdso/note.S`
Supplies ELF note data for the VDSO PT_NOTE segment, currently embedding `LINUX_VERSION_CODE`. It also emits RISC-V feature metadata via `emit_riscv_feature_1_and`.

Integration role is ELF metadata only. ABI relevance is mostly tooling/debugging.

## `sources/bpf-next/arch/riscv/kernel/vdso/rt_sigreturn.S`
VDSO trampoline for `rt_sigreturn`. It loads `__NR_rt_sigreturn` into `a7` and performs `ecall`, with signal-frame CFI annotations.

Integration role is essential for native signal return under MMU builds. Risk is ABI-sensitive but minimal in implementation.

## `sources/bpf-next/arch/riscv/kernel/vdso/sys_hwprobe.S`
Raw syscall wrapper symbol `riscv_hwprobe` used by the VDSO C implementation as a fallback path. It issues `ecall` with `__NR_riscv_hwprobe`.

Integration role is the escape hatch when cached VDSO answers are insufficient.

## `sources/bpf-next/arch/riscv/kernel/vdso/vdso.S`
Embeds the built VDSO ELF image into the kernel binary by `incbin` between `vdso_start` and `vdso_end`, page-aligned. The path can be overridden via `__VDSO_PATH`.

Integration role is the bridge from the VDSO build artifact to the runtime mapper in `vdso.c`.

## `sources/bpf-next/arch/riscv/kernel/vdso/vdso.lds.S`
Linker script for the VDSO shared object. It lays out dynamic sections, rodata, notes, EH frames, text, and alternative sections, defines explicit program headers, and exports only intended `__vdso_*` symbols under version `LINUX_4.15`.

Key integration details are `VDSO_VVAR_SYMS`, optional `HAS_VGETTIMEOFDAY`, omission of compat-only hwprobe/getrandom exports, and the single `PT_LOAD` executable mapping. Risk is direct ABI impact: symbol-version or layout changes alter the userspace contract.

## `sources/bpf-next/arch/riscv/kernel/vdso/vgetrandom-chacha.S`
Stackless ChaCha20 block function for VDSO getrandom support. `__arch_chacha20_blocks_nostack` generates 64-byte blocks from a key and counter, using 32-bit word operations and preserving callee-saved registers by spilling them to the stack.

Important details are the quarter-round macros (`ROTRI`, `OP_4REG`) and the explicit zeroing of sensitive counter/state registers before return. Integration role is cryptographic backend for VDSO `getrandom`. Risk is cryptographic correctness and constant-time expectations; this is performance- and security-sensitive assembly.

## `sources/bpf-next/arch/riscv/kernel/vdso/vgettimeofday.c`
Simple wrappers mapping the VDSO ABI names `__vdso_clock_gettime`, `__vdso_gettimeofday`, and `__vdso_clock_getres` onto generic `__cvdso_*` implementations.

Integration role is symbol exposure. The file is intentionally thin.

## `sources/bpf-next/arch/riscv/kernel/vdso_cfi/Makefile`
Build wrapper for a CFI-enabled copy of the VDSO. It sets `VDSO_CFI_BUILD := 1`, copies the source `.c`/`.S` files from the main VDSO directory into the `vdso_cfi` object directory, includes the main VDSO Makefile, and cleans up copied sources.

Integration role is build-system indirection to produce a second VDSO binary compiled with `-fcf-protection=full` and extra ISA suffixes. Risk is duplication/copy maintenance: this scheme depends on wildcard source copying staying in sync with the main VDSO directory.

## `sources/bpf-next/arch/riscv/kernel/vdso_cfi/vdso-cfi.S`
Defines `vdso_cfi_start`/`vdso_cfi_end` by reusing `../vdso/vdso.S` with different macros and `__VDSO_PATH`. It embeds `arch/riscv/kernel/vdso_cfi/vdso-cfi.so`.

Integration role is the kernel-resident image for the CFI VDSO selected in `vdso.c`.

## `sources/bpf-next/arch/riscv/kernel/vec-copy-unaligned.S`
Vectorized misaligned-copy helpers used by unaligned access benchmarking: `__riscv_copy_vec_words_unaligned` and `__riscv_copy_vec_bytes_unaligned`. They use `zve32x` vector loads/stores over fixed chunk sizes without pre-aligning buffers.

Integration role is performance measurement support in `unaligned_access_speed.c`, not general memcpy replacement. Risk is limited to benchmark fidelity; the functions explicitly truncate sizes to a word or 8-byte multiple.

## `sources/bpf-next/arch/riscv/kernel/vector.c`
Main vector-extension task-state management. It probes and fixes `riscv_v_vsize`, allocates/frees per-task vector save areas, detects vector instructions, handles first-use traps, manages per-task vector-state policy, and exposes a sysctl for default user access.

Important functions include `riscv_v_setup_vsize()`, `riscv_v_setup_ctx_cache()`, `insn_is_vector()`, `riscv_v_thread_alloc/free()`, `riscv_v_first_use_handler()`, and the `riscv_v_vstate_ctrl_*` getters/setters. First-use handling allocates `current->thread.vstate.datap`, enables vector state in regs, and marks it for restore. Policy bits encode current, next, and inherit semantics in `thread.vstate_ctrl`.

Integration role is deep: traps, ptrace, signal handling, task lifecycle, syscalls/prctl, and hwprobe all depend on it. Risk is SMP homogeneity and lazy-allocation correctness; the file explicitly rejects mixed `vlenb` systems.

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions.c`
Central registry and query helper for vendor ISA extensions. It builds `riscv_isa_vendor_ext_list[]` from enabled vendor submodules and implements `__riscv_isa_vendor_extension_available()` for either all-harts or per-CPU checks.

Integration role is shared capability infrastructure used by hwprobe and cpufeature consumers. Risk is low, but the switch statement must stay synchronized with enabled vendor modules and vendor IDs.

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/Makefile`
Build manifest for vendor extension support and vendor-specific hwprobe helpers. Each object is gated by its corresponding `CONFIG_RISCV_ISA_VENDOR_EXT_*`.

Integration role is build-time wiring only.

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/andes.c`
Declares the Andes vendor extension list, currently only `xandespmu`, and exports it as `riscv_isa_vendor_ext_list_andes`.

Integration role is static metadata for cpufeature/vendor-extension parsing.

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/mips.c`
Declares the MIPS vendor extension list, currently `xmipsexectl`, in `riscv_isa_vendor_ext_list_mips`.

This is static metadata with no runtime logic beyond structure initialization.

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/mips_hwprobe.c`
Implements hwprobe exposure for MIPS vendor extensions. `hwprobe_isa_vendor_ext_mips_0()` uses the common `VENDOR_EXTENSION_SUPPORTED` macro and the per-hart bitmap list to fill a `RISCV_HWPROBE_KEY_VENDOR_EXT_MIPS_0` style response.

Integration role is the vendor-specific hook called from `sys_hwprobe.c`.

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/sifive.c`
Declares SiFive vendor extensions exposed to Linux: `xsfvfnrclipxfqf`, `xsfvfwmaccqqq`, `xsfvqmaccdod`, and `xsfvqmaccqoq`. Exported as `riscv_isa_vendor_ext_list_sifive`.

Integration role is metadata feeding common vendor-extension handling.

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/sifive_hwprobe.c`
Hwprobe exposure for SiFive vendor extensions. `hwprobe_isa_vendor_ext_sifive_0()` checks the per-hart vendor bitmap and sets corresponding UAPI bits through `VENDOR_EXT_KEY(...)`.

Integration role is a vendor-specific extension-reporting hook. Risk is ABI mapping correctness between internal bit numbers and UAPI flags.

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/thead.c`
Declares T-Head vendor extension metadata, currently `xtheadvector`, and provides `disable_xtheadvector()` to clear that bit from all possible CPUs and the all-harts aggregate bitmap.

Integration role is notable because it includes a runtime mutator, not just metadata. That suggests other code may disable T-Head vector support globally when unusable.

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/thead_hwprobe.c`
Hwprobe exposure for T-Head vendor extensions. `hwprobe_isa_vendor_ext_thead_0()` publishes `XTHEADVECTOR` support through the common macro machinery.

Integration role is the T-Head-specific reporting hook used by `sys_hwprobe.c`.

## `sources/bpf-next/arch/riscv/kernel/vmcore_info.c`
Appends RISC-V-specific values to vmcoreinfo for crash dump tools: physical RAM base, virtual layout constants, KASLR offset, and current `satp`. `arch_crash_save_vmcoreinfo()` uses `VMCOREINFO_NUMBER()` and raw string append helpers.

Integration role is post-crash tooling support. ABI relevance is with kdump analysis tooling rather than runtime code.

## `sources/bpf-next/arch/riscv/kernel/vmlinux-xip.lds.S`
Linker script for execute-in-place kernels. It separates ROM-resident text/rodata from RAM-copied writable sections, defines kernel segment boundaries, places SoC init tables, trap sections, percpu data, relocation sections, and copied-data markers.

Key symbols include `_xiprom`, `_exiprom`, `__data_loc`, `_edata_loc`, and the adjusted `LOAD_OFFSET` after transitioning from ROM to RAM placement. Integration role is binary layout and boot/runtime relocation for XIP builds. Risk is very high for boot correctness; section ordering and LMA/VMA calculations are fundamental.

## `sources/bpf-next/arch/riscv/kernel/vmlinux.lds.S`
Primary non-XIP linker script for the RISC-V kernel image. It defines text/init/data/bss/percpu layout, alternative patching sections, relocation tables, EFI-specific boundaries, and exported debug/modinfo/ELF sections.

Important layout hooks are `HEAD_TEXT_SECTION`, `INIT_TEXT`, `RO_DATA`, `RW_DATA`, `PERCPU_SECTION`, `__rela_dyn_start/end`, and `__alt_start/end`. Integration role is core binary ABI/layout. Risks are broad: any section misplacement affects boot, alternatives, relocatable kernels, or EFI images.

## `sources/bpf-next/arch/riscv/kvm/Kconfig`
Kconfig entry for RISC-V KVM support. `CONFIG_KVM` depends on `RISCV_SBI && MMU`, selects generic KVM/IRQ/MSI/dirty-log infrastructure, and describes host-side virtualization support.

Integration role is feature gating for the KVM subtree. No code logic here, but the selects show expected generic subsystem dependencies.

## `sources/bpf-next/arch/riscv/kvm/Makefile`
Build manifest for RISC-V KVM. It includes the generic KVM make fragment, adds `-I $(src)`, builds `kvm.o`, and enumerates component objects such as `aia*`, `gstage`, `vcpu*`, `vm*`, and optional PMU support.

Integration role is compilation ordering and config-driven composition. Study note: the file makes the subsystem shape visible even without the source bodies, especially the split between SBI emulation, VCPU state, timer, MMU, and interrupt-controller support.
