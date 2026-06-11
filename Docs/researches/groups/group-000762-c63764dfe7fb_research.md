## `sources/bpf-next/arch/m68k/kernel/head.S`
- Early MMU boot path for classic m68k: consumes bootinfo records, classifies CPU/MMU/FPU/machine, builds initial page tables, enables MMU/caches, initializes early serial/console, then enters `start_kernel`.
- Key symbols/macros: exported `kernel_pg_dir`, `availmem`, `m68k_init_mapped_size`, cache mode globals; helpers `mmu_map`, `mmu_map_tt`, `mmu_engage`, table allocators, `get_bi_record`, `serial_*`, `console_*`; heavy `CONFIG_*` branches per platform and CPU family.
- Integration/risk/study notes: tightly coupled to bootinfo tags, page-table bit definitions, trap/vector init, and machine-specific address maps; correctness depends on exact CPU/MMU semantics, temporary mappings, cache attributes, and platform I/O windows. Study the control flow from `__start` through `mmu_init`, `mmu_fixup`, `mmu_engage`, then the machine-specific serial/console paths.

## `sources/bpf-next/arch/m68k/kernel/ints.c`
- Core IRQ setup glue: initializes auto-vector IRQ chips, optional user-vector IRQ range, controller overrides, startup/shutdown vector patching, Q40 IRQ canonicalization, and bad-interrupt accounting.
- Important symbols: `auto_irq_chip`, `user_irq_chip`, `m68k_setup_auto_interrupt()`, `m68k_setup_user_interrupt()`, `m68k_setup_irq_controller()`, `m68k_irq_startup_irq()`, `handle_badint()`, extern fixup words `auto_irqhandler_fixup`/`user_irqvec_fixup`.
- Integration/risk/study notes: writes directly into `vectors[]`, so correctness depends on trap/vector assembly stubs and vector numbering (`IRQ_AUTO_*`, `IRQ_USER`, `VEC_SPUR`). Note the user-vector setup loop starts at IRQ 0-relative indices; verify that against the arch IRQ numbering contract if auditing behavior.

## `sources/bpf-next/arch/m68k/kernel/ints.h`
- Minimal local header exposing `handle_badint()` to assembly/C users.
- Dependency surface is intentionally tiny: only `struct pt_regs` forward declaration and `asmlinkage`.
- Study note: this header is ABI glue for interrupt entry code, not a policy interface.

## `sources/bpf-next/arch/m68k/kernel/irq.c`
- Runtime IRQ dispatch wrapper: `do_IRQ()` installs `irq_regs`, brackets `generic_handle_irq()` with `irq_enter/exit()`, and restores previous regs; also exposes spurious interrupt stats through `/proc/interrupts`.
- Important symbols: `do_IRQ`, global `atomic_t irq_err_count`, `arch_show_interrupts()`.
- Integration/risk/study notes: depends on assembly stubs passing the logical IRQ number correctly and on `ints.c`/machine code mapping vectors to Linux IRQs. Simple file, but it sits on the hot path.

## `sources/bpf-next/arch/m68k/kernel/machine_kexec.c`
- Arch kexec handoff: copies relocation stub into `control_code_page`, disables IRQs, flushes caches, encodes CPU/MMU flags, and jumps into relocation code.
- Important symbols: `machine_kexec()`, `relocate_new_kernel`, `relocate_new_kernel_size`, `cpu_mmu_flags = m68k_cputype | (m68k_mmutype << 8)`.
- Integration/risk/study notes: `prepare/cleanup/shutdown/crash_shutdown` are stubs here; real correctness lives in `relocate_kernel.S` and in the kimage indirection list layout. Cache/MMU state assumptions are architecture-critical.

## `sources/bpf-next/arch/m68k/kernel/module.c`
- Module relocation and post-load fixup for 32-bit m68k ELF modules.
- Important symbols: `apply_relocate()` handles `R_68K_32` and `R_68K_PC32`; `apply_relocate_add()` handles RELA equivalents; `module_finalize()` invokes `module_fixup()` over `mod->arch.fixup_*`.
- Integration/risk/study notes: unsupported relocation types fail module load; fixups only adjust `m68k_memoffset` and `m68k_virt_to_node_shift` under `CONFIG_MMU`. Watch the raw pointer arithmetic and the assumption that undefined symbols are already resolved.

## `sources/bpf-next/arch/m68k/kernel/pcibios.c`
- Arch PCI policy hooks for resource alignment, bridge enabling, and bus fixups.
- Important symbols: `pcibios_align_resource()`, `pcibios_enable_device()`, `pcibios_fixup_bus()`.
- Integration/risk/study notes: I/O alignment preserves low-10-bit legacy ISA safety. `pcibios_enable_device()` uses `newcmd` without initializing it from `cmd`, which is a visible bug risk before the bridge-enable OR operation.

## `sources/bpf-next/arch/m68k/kernel/process.c`
- Process/thread architecture support: idle/reboot/halt/poweroff hooks, register dump, clone wrappers, thread copy/setup, FPU save/restore for fork/core dump, and stack-frame based `__get_wchan()`.
- Important symbols: `m68k_clone()`, `m68k_clone3()`, `copy_thread()`, `elf_core_copy_task_fpregs()`, `ret_from_fork`, `ret_from_kernel_thread`, `show_regs()`.
- Integration/risk/study notes: deeply tied to `pt_regs`, `switch_stack`, FPU format differences, and thread layout. Clone wrappers unpack syscall arguments from registers instead of generic calling convention; `copy_thread()` is the key study point.

## `sources/bpf-next/arch/m68k/kernel/process.h`
- Declares the arch-specific clone entry wrappers used by syscall/entry code.
- Important symbols: `m68k_clone`, `m68k_clone3`.
- Study note: this is syscall ABI glue, not generic task API.

## `sources/bpf-next/arch/m68k/kernel/ptrace.c`
- Implements ptrace register access, single-step control, syscall trace hooks, and minimal regset support for FDPIC ELF core dumps.
- Important symbols: `regoff[]`, `get_reg()/put_reg()`, `user_enable_single_step()`, `arch_ptrace()`, `syscall_trace_enter()/leave()`, `task_user_regset_view()`.
- Integration/risk/study notes: stack/register mapping is architecture-specific and sensitive to `stkadj` and split `switch_stack`/`pt_regs` layout; SR writes are masked by `SR_MASK`. Good study entry: how `PT_USP`, `PT_SR`, and `PT_PC` are treated specially.

## `sources/bpf-next/arch/m68k/kernel/ptrace.h`
- Declares syscall trace entry/exit helpers for low-level entry code.
- Important symbols: `syscall_trace_enter`, `syscall_trace_leave`.
- Study note: this header exists to bridge assembly syscall paths to C tracing logic.

## `sources/bpf-next/arch/m68k/kernel/relocate_kernel.S`
- Standalone relocation stub used by kexec: disables MMU according to CPU/MMU type, walks the kimage indirection list, copies pages, flushes caches, and jumps to the new kernel entry.
- Important symbols/config: `MMU_BASE` bit packing, `M68K_FIXUP_MEMOFFSET` records for `virt_to_phys` patching, destination/source/indirection bit tests in each entry.
- Integration/risk/study notes: tightly coupled to `machine_kexec()`’s `cpu_mmu_flags` encoding and kimage list format. High ABI sensitivity: MMU register sequences differ for 68851/030 vs 040/060.

## `sources/bpf-next/arch/m68k/kernel/setup.c`
- Thin compile-time dispatcher: includes either `setup_mm.c` or `setup_no.c`, and exports `mach_beep` when enabled.
- Important configuration: `CONFIG_MMU` selects the entire setup implementation body.
- Study note: real behavior lives in the included file; this wrapper defines the MMU vs nommu split point.

## `sources/bpf-next/arch/m68k/kernel/setup_mm.c`
- MMU system setup: parses bootinfo, records machine/CPU/FPU/MMU state, runs machine `config_*`, reserves initrd, initializes paging, ISA/NVRAM/NATFEAT/DVMA extras, and provides `/proc/cpuinfo` plus optional `/proc/hardware`.
- Important symbols: globals `m68k_machtype`, `m68k_cputype`, `m68k_mmutype`, `m68k_memory[]`, `mach_*` function pointers; `m68k_parse_bootinfo()`, `setup_arch()`, `arch_cpu_finalize_init()`, `arch_nvram_ops`.
- Integration/risk/study notes: depends directly on `head.S`-initialized CPU fields and bootinfo layout. Unknown tags are delegated by machine type. Security-relevant detail: `BI_RNG_SEED` is consumed and zeroed to prevent reuse across kexec.

## `sources/bpf-next/arch/m68k/kernel/setup_no.c`
- Non-MMU/uClinux setup: derives RAM bounds from linker symbols, calls `config_BSP()`, imports U-Boot args, sets memblock ranges, handles initrd reserve, initializes paging, and publishes basic CPU info.
- Important symbols: exported `memory_start`, `memory_end`, `command_line`, `mach_sched_init`, `mach_reset`, `mach_halt`, `cpuinfo_op`.
- Integration/risk/study notes: much flatter than MMU setup; behavior depends on board support package hooks and linker-provided `_ramstart/_ramend/_rambase`. Good contrast file for MMU-vs-nommu boot flow.

## `sources/bpf-next/arch/m68k/kernel/signal.c`
- Full signal delivery/return implementation for m68k, including classic and RT frames, FPU context save/restore, exception-frame reshaping, syscall restart policy, altstack handling, and user-resume processing.
- Important symbols: `sigframe`, `rt_sigframe`, `restore_sigcontext()`, `setup_frame()`, `setup_rt_frame()`, `do_sigreturn()`, `do_rt_sigreturn()`, `do_notify_resume()`, extensive `CONFIG_MMU`/`CONFIG_FPU`/CPU-family branches.
- Integration/risk/study notes: this is ABI-critical user/kernel boundary code. Risks cluster around trap-frame format handling (`stkadj`, `formatvec`), FPU frame validation, and injected return trampolines (`sigreturn`/`rt_sigreturn`). Study the flow: capture context, place frame, patch registers, then reverse it on return.

## `sources/bpf-next/arch/m68k/kernel/signal.h`
- Declares the C handlers used by signal/trap return paths.
- Important symbols: `do_notify_resume`, `do_sigreturn`, `do_rt_sigreturn`.
- Study note: assembly entry code depends on these exact signatures.

## `sources/bpf-next/arch/m68k/kernel/sun3-head.S`
- Separate early boot path for Sun-3: sets function codes/context, mirrors bootloader segment mappings into kernel virtual space, disables caches, switches to kernel stack, runs `sun3_init`, `base_trap_init`, and `start_kernel`.
- Important symbols: `swapper_pg_dir`, `pg0`, `kernel_pmd_table`, `kernel_pg_dir`, `availmem`, low-level Sun-3 control register constants.
- Integration/risk/study notes: this is not the generic `head.S` flow; it assumes Sun-3 MMU/segment hardware and 8 KiB pages. Boot mapping migration is the key behavior to study.

## `sources/bpf-next/arch/m68k/kernel/sys_m68k.c`
- Arch-specific syscalls and cache/TLB-sensitive helpers: `sys_mmap2`, `sys_cacheflush`, `sys_atomic_cmpxchg_32`, thread-area getters/setters, and a no-op atomic barrier.
- Important symbols: MMU-specific `cache_flush_040()/060()`, `virt_to_phys_040()/060()`, page-table walk in `sys_atomic_cmpxchg_32()`, nommu fallbacks.
- Integration/risk/study notes: heavy CPU-family divergence and direct MMU/cache instruction use. `sys_atomic_cmpxchg_32()` emulates atomicity via page-table validation plus fault retry, so it is correctness-sensitive under concurrent VM changes.

## `sources/bpf-next/arch/m68k/kernel/syscalls/Makefile`
- Generates arch syscall headers from `syscall.tbl` using generic scripts.
- Important build products: generated UAPI `unistd_32.h` and internal `syscall_table.h`; uses `syscallhdr.sh` and `syscalltbl.sh`.
- Integration/risk/study notes: this file defines the codegen path that feeds both userspace syscall numbers and the assembly syscall table include.

## `sources/bpf-next/arch/m68k/kernel/syscalls/syscall.tbl`
- Declarative syscall number map for m68k, including legacy compat entries, arch-specific syscalls, and modern time64 additions.
- Important content: `cacheflush`=`123`, `get/set_thread_area`=`333/334`, `atomic_cmpxchg_32`=`335`, `atomic_barrier`=`336`, `clone3`=`435`; many legacy `*_time32` and `*_16` entry points remain present.
- Integration/risk/study notes: this table is the syscall ABI source of truth for generated headers and `sys_call_table`. Number changes are ABI breaks.

## `sources/bpf-next/arch/m68k/kernel/syscalltable.S`
- Defines `sys_call_table` in `.rodata` by including the generated `asm/syscall_table.h`.
- Important configuration: nommu aliases `sys_mmap2` to `sys_mmap_pgoff` before table expansion.
- Integration/risk/study notes: tiny file, but it is the final assembly binding between syscall numbers and entry symbols.

## `sources/bpf-next/arch/m68k/kernel/time.c`
- Generic m68k time/RTC glue: machine entropy hook, optional LED heartbeat, generic RTC exposure over `rtc-generic`, and `time_init()` delegating to machine scheduler init.
- Important symbols: `mach_random_get_entropy`, `mach_hwclk`, `mach_get_rtc_pll`, `mach_set_rtc_pll`, `timer_heartbeat()`, `time_init()`.
- Integration/risk/study notes: mostly machine-hook fanout. RTC behavior depends on whether `RTC_DRV_GENERIC` is builtin and whether platform code supplies the callbacks.

## `sources/bpf-next/arch/m68k/kernel/traps.c`
- Main trap/bus-error handler implementation: vector name tables, CPU-specific bus/access fault decoding (030/040/060/ColdFire/Sun3), kernel oops display, user signal mapping, exception-table fixups, and register/stack dump helpers.
- Important symbols: `buserr_c()`, `trap_c()`, `die_if_kernel()`, `show_registers()`, `show_stack()`, CPU-specific helpers like `access_error040()`, `access_error060()`, `bus_error030()`.
- Integration/risk/study notes: another architecture-critical file with deep dependence on stack frame layouts and MMU fault semantics. Fault decoding, writeback cleanup, and `do_page_fault()` interaction are the main study areas.

## `sources/bpf-next/arch/m68k/kernel/traps.h`
- Declares trap-side C entry points and helpers used by low-level assembly/FPU emulation paths.
- Important symbols: `buserr_c`, `fpemu_signal`, `fpsp040_die`, `set_esp0`.
- Study note: part of the trap entry ABI surface.

## `sources/bpf-next/arch/m68k/kernel/uboot.c`
- Appends U-Boot-supplied command line and optional initrd info by decoding the startup stack convention captured in `_init_sp`.
- Important symbols: `parse_uboot_commandline()`, `process_uboot_commandline()`, use of `sp[2..5]` for initrd/cmdline pointers.
- Integration/risk/study notes: depends on bootloader stack ABI remaining intact and on the pointed memory still being valid. `process_uboot_commandline()` always injects a separating space if capacity remains.

## `sources/bpf-next/arch/m68k/kernel/vectors.c`
- Owns the runtime exception vector table and early/default population logic.
- Important symbols: `vectors[256]`, `base_trap_init()`, `trap_init()`, entry stubs `system_call`, `buserr`, `trap`, plus optional FPU emulator/FPSP/IFPSP vectors.
- Integration/risk/study notes: central junction between assembly exception entry and higher-level trap/IRQ code. `base_trap_init()` only seeds a few vectors; `trap_init()` fills the full table and applies CPU/FPU/machine-specific overrides.

## `sources/bpf-next/arch/m68k/kernel/vectors.h`
- Minimal declaration header for `base_trap_init()`.
- Study note: used during early boot before full trap init.

## `sources/bpf-next/arch/m68k/kernel/vmlinux.lds.S`
- Top-level linker script selector for m68k.
- Important configuration: MMU non-ColdFire builds define ELF `PHDRS` and include either `vmlinux-sun3.lds` or `vmlinux-std.lds`; otherwise include `vmlinux-nommu.lds`.
- Integration/risk/study notes: this is the high-level branch point for image layout; exact section placement lives in the included scripts, not shown here.

## `sources/bpf-next/arch/m68k/lib/Makefile`
- Lists m68k-specific lib objects and conditionally includes MMU/usercopy, software mul/div/mod helpers, and checksum code.
- Important configuration: `CONFIG_MMU`, `CONFIG_CPU_HAS_NO_MULDIV64`, `CONFIG_GENERIC_CSUM`.
- Integration/risk/study notes: this determines when fallback arithmetic assembly becomes part of the arch library and when generic checksum code is bypassed.

## `sources/bpf-next/arch/m68k/lib/checksum.c`
- Hand-optimized checksum and checksum-copy routines for networking, with alignment handling, longword-unrolled loops, and exception-safe user copies.
- Important symbols: `csum_partial()`, `csum_and_copy_from_user()`, `csum_partial_copy_nocheck()`, inline assembly with `moves*` plus `__ex_table` fixups.
- Integration/risk/study notes: performance- and fault-sensitive code. The user-copy variant returns zeroed checksum on exception via fixup code; study the alignment split and the exception table entries.

## `sources/bpf-next/arch/m68k/lib/divsi3.S`
- Software signed 32-bit division helper built in libgcc style for CPUs lacking hardware support.
- Important symbols: exported `__divsi3`, dependency on `__udivsi3`, sign tracking in `d2`, CPP register/immediate prefix macros for portability.
- Integration/risk/study notes: only built when configured fallback arithmetic is needed. Behavior relies on the companion unsigned divide helper and on ABI-compatible symbol naming/export.
