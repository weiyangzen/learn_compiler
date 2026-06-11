## `sources/bpf-next/arch/parisc/kernel/firmware.c`
- Purpose: central PA-RISC PDC/IODC wrapper layer. It serializes firmware calls, translates between kernel virtual/physical pointers, hides 32-bit vs 64-bit firmware width differences, and exposes many `pdc_*` helpers used by boot, inventory, power, console, storage, PCI, memory, and PAT code.
- Important symbols/config: `pdc_lock` guards firmware entry and shared result buffers `pdc_result`/`pdc_result2`; `mem_pdc_call(...)` dispatches to `real32_call` or `real64_call` based on `CONFIG_64BIT` and `parisc_narrow_firmware`; `f_extend()` and `convert_to_wide()` repair narrow-firmware addresses/results for 64-bit kernels; `set_firmware_width()` probes `PDC_MODEL_CAPABILITIES`; `real32_call()`/`real64_call()` build ABI-specific real-mode stack frames (`struct narrow_stack` / `struct wide_stack`) for assembly trampolines.
- Dependencies: heavy dependence on `PAGE0`, `asm/pdc.h`, `asm/pdcpat.h`, and many PDC opcodes/constants; callers must pass buffers suitable for firmware DMA-like writes and many wrappers use `__pa()` on caller buffers or temporary static buffers.
- Integration role: this is the firmware syscall boundary for the arch. `inventory.c` uses system-map/PAT/memory queries from here; `head.S` and `hpmc.S` rely on the underlying real-mode call ABI; console and panic paths use `pdc_iodc_print`, `pdc_iodc_getc`, and soft-power/reset helpers; SMP/PAT code uses CPU/cell/IRT routines here.
- Risks/study notes: correctness depends on strict locking and buffer reuse discipline; several wrappers copy arbitrary lengths into static buffers (`pdc_chassis_info`, `pdc_stable_*`, `pdc_iodc_read`) and assume caller-provided sizes are firmware-safe; many calls have legacy fallback semantics and mixed return conventions; narrow-firmware-on-64-bit support is subtle, especially where returned arrays contain addresses (`pdc_mem_pdt_read_entries()` explicitly warns against narrow mode).

## `sources/bpf-next/arch/parisc/kernel/ftrace.c`
- Purpose: PA-RISC ftrace backend for function tracing, function-graph tracing, dynamic patching, and kprobes-on-ftrace.
- Important symbols/config: `ftrace_function_trampoline()` is the runtime hook that invokes `ftrace_func`; `prepare_ftrace_return()` rewrites the saved return pointer to `parisc_return_to_handler` when graph tracing is enabled; `ftrace_graph_enable` is a static key; dynamic ftrace uses `ftrace_make_call()` / `ftrace_make_nop()` and `ftrace_call_adjust()`.
- Dependencies: relies on PA-RISC instruction encoding details, function descriptors on `CONFIG_64BIT`, and text patching via `__patch_text()` / `__patch_text_multiple()`. It also uses core ftrace, jump labels, kprobes, and `copy_from_kernel_nofault()`.
- Integration role: translates generic tracing decisions into actual patchable instruction sequences in function prologues. The 64-bit trampoline arrays embed either direct branch-via-register sequences or alignment-specific variants depending on `rec->ip & 0x4`.
- Risks/study notes: `ftrace_modify_call()` is a stub returning `0`, so dynamic retargeting appears unsupported/unused here; trampoline patching assumes the reserved patchable area is all NOPs before modification; 64-bit alignment handling is architecture-specific and easy to break if prologue layout changes.

## `sources/bpf-next/arch/parisc/kernel/hardware.c`
- Purpose: static hardware identification database plus CPU-model decoding helpers for PA-RISC systems and devices.
- Important symbols/config: `hp_hardware_list[] __initdata` maps `(hw_type, hversion, sversion)` triples to human-readable names; `hp_cpu_type_mask_list[] __initdata` maps masked CPU model values to `enum cpu_type`; `cpu_name_version` exposes display strings per `cpu_type`; `parisc_hardware_description()` and `parisc_get_cpu_type()` are the main lookup helpers.
- Dependencies: uses `asm/hardware.h` types like `struct hp_hardware`, `struct parisc_device_id`, and `enum cpu_type`. Everything is boot-time oriented via `__initdata` / `__init`.
- Integration role: device inventory and CPU setup code can turn firmware IDs into readable model names and normalized CPU family types without hardcoding logic in multiple places.
- Risks/study notes: table-driven and manually curated, so omissions/duplicates are a maintenance risk; lookups are linear scans; fallback naming in `parisc_hardware_description()` is intentionally limited and only covers a few generic classes when exact matches are absent; `parisc_get_cpu_type()` panics if no mask matches.

## `sources/bpf-next/arch/parisc/kernel/head.S`
- Purpose: low-level kernel entry path for the boot CPU and SMP secondary CPUs. It clears BSS, captures bootloader args, builds initial page tables, switches to virtual mode, installs interrupt vectors, and enters `start_parisc`/`smp_callin`.
- Important symbols/config: `boot_args` stores the four bootloader args; `parisc_kernel_start` is the main entry; startup page-table population uses `swapper_pg_dir`, `pmd0`, `pg0`, and `_PAGE_KERNEL_RWX`; `common_stext` is shared boot/secondary setup; `smp_slave_stext` is the AP path; `fault_vector_11` vs `fault_vector_20` selection depends on CPU generation; 64-bit builds also initialize `_mcount` function descriptor state for function tracing.
- Dependencies: hard dependence on page-zero firmware fields (`MEM_PDC_LO/HI`, console fields, rendezvous slots), assembler macros from `asm/assembly.h`, and layout constants from `asm-offsets.h`, `pgtable.h`, and `psw.h`.
- Integration role: this is the bridge from firmware/bootloader physical execution to Linux virtual execution. It also writes SMP rendezvous addresses back into page zero for firmware-assisted CPU startup.
- Risks/study notes: the code mixes PA1.1 and PA2.0/wide-mode transitions carefully; early 64-bit mode switch and PDC default-PSW setup are critical for Superdome/PAT behavior; page-table initialization only maps an initial window and assumes later C code will remap fully; failure paths print via raw IODC with hand-built call frames.

## `sources/bpf-next/arch/parisc/kernel/hpmc.S`
- Purpose: real-mode High Priority Machine Check handler. It tries to salvage diagnostic state, reset I/O, initialize console IODC, then resume into the normal trap path in virtual mode with trap code `1`.
- Important symbols/config: `os_hpmc` is the entry; `hpmc_iodc_buf`, `hpmc_raddr`, and `hpmc_pim_data` are dedicated BSS buffers; it calls `PDC_PIM_HPMC`, `PDC_IO`, `PDC_IODC_READ`, then the loaded IODC `ENTRY_INIT_MOD_DEV`, and finally jumps to `intr_save`.
- Dependencies: depends on PDCE_PROC entry in `arg0`, page-zero console offsets, `swapper_pg_dir`, and trap/PSW macros. It reuses `toc_stack` as the HPMC stack because IODC requires a large stack.
- Integration role: gives the kernel a chance to preserve PIM state and produce useful diagnostics instead of immediately hard resetting on machine checks.
- Risks/study notes: comments explicitly call out missing MP synchronization and limited safety checking before returning to the fault path; it deliberately invalidates the handler checksum to block nested HPMCs; if any firmware step fails it falls back to PDC broadcast reset, then to a raw I/O broadcast register reset.

## `sources/bpf-next/arch/parisc/kernel/inventory.c`
- Purpose: firmware-driven memory and device discovery for three PA-RISC firmware families: PAT, SYSTEM_MAP, and legacy “Snake”.
- Important symbols/config: `pdc_type` is the detected firmware mode; `setup_pdc()` probes `pdc_system_map_find_mods()`, PAT cell APIs, then falls back to CPU bus-id heuristics; memory population flows through `set_pmem_entry()`, `pagezero_memconfig()`, `pat_memconfig()`, or `sprockets_memconfig()`; device enumeration uses `pat_inventory()`, `system_map_inventory()`, and `snake_inventory()`.
- Dependencies: depends heavily on wrapper APIs from `firmware.c`, global `pmem_ranges`, PARISC device allocation/registration (`alloc_pa_dev`, `register_parisc_device`, `walk_central_bus`), and optional `FW_CFG_SYSFS` support for QEMU.
- Integration role: establishes the arch’s canonical physical memory map and the registered parisc device tree early in boot. It also records PAT cell metadata and enables PxTLB serialization when Merced bus hardware is found.
- Risks/study notes: memory-range validation is strict and panics on page-size misalignment; multiple paths degrade to page-zero-only memory discovery when richer firmware calls fail; PAT parsing intentionally filters to “usable RAM” descriptors only; legacy Snake discovery is heuristic and limited to top-level BA plus function scans.

## `sources/bpf-next/arch/parisc/kernel/irq.c`
- Purpose: PA-RISC CPU interrupt controller backend, IRQ allocation/affinity helpers, `/proc/interrupts` reporting, and optional IRQ-stack execution.
- Important symbols/config: `cpu_eiem` is the global enable mask mirrored into hardware EIEM; `local_ack_eiem` is a per-CPU in-progress mask preventing reentry between `ack` and `eoi`; `cpu_interrupt_type` defines the irq_chip; `txn_alloc_irq()`, `txn_alloc_addr()`, and `txn_alloc_data()` expose IRQ transaction tuples to device-side interrupt routing code; `do_cpu_irq_mask()` is the external-interrupt dispatch entry from assembly.
- Dependencies: uses PA-RISC control registers (`mfctl(23)`, `mtctl(...,23)`, `set_eiem()`), SMP NOP IPIs, generic IRQ core, and optional `CONFIG_IRQSTACKS` / `CONFIG_SOFTIRQ_ON_OWN_STACK`.
- Integration role: maps external interrupt bits to Linux virtual IRQs, manages per-CPU/per-device IRQ semantics, and enforces affinity/redirect logic before calling `generic_handle_irq()`.
- Risks/study notes: big-endian bit numbering is encoded in `EIEM_MASK`; dispatch picks the highest-priority pending bit via `fls_long`; IRQ-stack recursion is serialized with `ldcw`; stack overflow diagnostics only cover kernel/IRQ stacks and can panic; masking semantics rely on all CPUs refreshing EIEM after interrupts or NOP IPIs.

## `sources/bpf-next/arch/parisc/kernel/jump_label.c`
- Purpose: PA-RISC static key backend that patches a site between `nop` and a short conditional-free branch.
- Important symbols/config: `reassemble_17()` encodes PA branch displacement fields; `arch_jump_label_transform()` emits either `INSN_NOP` or a `b,n` instruction (`0xe8000002 | ...`) using a 17-bit displacement from `jump_entry_code()` to `jump_entry_target()`.
- Dependencies: uses generic jump-label metadata and low-level `patch_text()` from text patching support.
- Integration role: enables runtime static-key toggling without full tracing/ftrace machinery.
- Risks/study notes: the branch reach is limited to 17-bit displacement after instruction-size adjustment (`distance -= 8`); overflow is fatal via `BUG_ON`; comment notes a wider-branch alternative could exist on 64-bit CPUs but is not implemented here.

## `sources/bpf-next/arch/parisc/kernel/kexec.c`
- Purpose: machine-specific kexec transition code for normal reboot into a new kernel image.
- Important symbols/config: `machine_shutdown()` stops secondary CPUs; `machine_kexec()` maps `image->control_code_page` at `FIX_TEXT_KEXEC`, copies `relocate_new_kernel`, patches embedded offsets for cmdline/initrd/free-mem, flushes caches/TLBs, disables interrupts, then jumps to the relocation stub; 64-bit builds synthesize an `Elf64_Fdesc` to call code via a function descriptor.
- Dependencies: depends on fixmap support, `relocate_new_kernel` binary blob layout and offset symbols, `PAGE0->mem_free`, and generic kexec `struct kimage`.
- Integration role: final arch handoff from a live kernel into the relocation trampoline that boots the replacement kernel.
- Risks/study notes: `machine_kexec_cleanup()` and `machine_crash_shutdown()` are empty; correctness depends on the relocation blob matching the patched offset symbols exactly; on 64-bit PA-RISC the function-descriptor calling convention matters even for temporary copied code.

## `sources/bpf-next/arch/parisc/kernel/kexec_file.c`
- Purpose: `kexec_file_load` loader for ELF kernels on PA-RISC.
- Important symbols/config: `elf_load()` calls `kexec_build_elf_info()` and `kexec_elf_load()`, sets `image->start` from ELF entry, converts segment destinations to physical addresses with `__pa()`, and optionally adds initrd and cmdline buffers via `kexec_add_buffer()`. Exported loader table is `kexec_file_loaders[]` with only `kexec_elf_ops`.
- Dependencies: generic ELF/kexec helpers, OF/FDT headers (included but not used in visible code), `PAGE0->mem_free` for cmdline placement lower bound.
- Integration role: prepares an in-memory physical-image layout that `machine_kexec()` can later execute.
- Risks/study notes: function always returns `NULL` and reports errors only via side effects/loader conventions; cmdline placement is constrained between `PAGE0->mem_free + PAGE_SIZE` and `kernel_load_addr`, so low-memory layout assumptions are embedded here; all segment `mem` fields are rewritten to physical addresses after ELF loading.

## `sources/bpf-next/arch/parisc/kernel/kgdb.c`
- Purpose: KGDB architecture support for PA-RISC, including trap notifier wiring, register marshaling, breakpoint patching, and single-step/continue handling.
- Important symbols/config: `arch_kgdb_ops.gdb_bpt_instr` is the breakpoint opcode; `kgdb_notifier` hooks die events; `pt_regs_to_gdb_regs()` / `gdb_regs_to_pt_regs()` translate between `pt_regs` and `struct parisc_gdb_regs`; `kgdb_arch_handle_exception()` handles `c`, `D`, `k`, and `s` packets, updates `iaoq`, PSW single-step bits, and uses `mtctl(...,0)` for stepping control.
- Dependencies: relies on PA-RISC trap encoding (`regs->iir`, `PARISC_KGDB_COMPILED_BREAK_INSN`), text patching (`__patch_text`), nofault reads, and generic KGDB notifier flow.
- Integration role: lets GDB stop kernel execution at breakpoints, inspect/modify full PA-RISC register state, and resume or single-step accurately through the PA instruction queue.
- Risks/study notes: the instruction queue (`iaoq[0]/[1]`) must be advanced manually after software break traps; notifier path disables local IRQs around KGDB handling; breakpoint insert/remove patch kernel text directly and assumes instruction-sized aligned access.

## `sources/bpf-next/arch/parisc/kernel/kprobes.c`
- Purpose: PA-RISC kprobes/kretprobes implementation, including breakpoint insertion, single-step emulation via out-of-line instruction slots, and trampoline-based return probes.
- Important symbols/config: per-CPU `current_kprobe` and `kprobe_ctlblk`; `arch_prepare_kprobe()` allocates an instruction slot and appends `PARISC_KPROBES_BREAK_INSN2`; `parisc_kprobe_break_handler()` sets up single-step or recursive-probe handling; `parisc_kprobe_ss_handler()` restores the original execution flow after executing the copied instruction; `trampoline_p` and `__kretprobe_trampoline()` support kretprobes.
- Dependencies: depends on instruction-slot management, text patching, cache flushes, and PA-RISC branch semantics via `iaoq`/`iir`.
- Integration role: implements the arch-specific part of dynamic instrumentation, and `ftrace.c` can route kprobes through ftrace when `CONFIG_KPROBES_ON_FTRACE` is enabled.
- Risks/study notes: branch recovery after single-step distinguishes absolute branch opcodes (`BE`, `BE,L`, `BV`, `BVE`) from relative flow; recursive probes are handled by saving/restoring prior probe state instead of invoking handlers; probes require 4-byte alignment.

## `sources/bpf-next/arch/parisc/kernel/module.c`
- Purpose: PA-RISC module loader backend: relocation application, GOT/function-descriptor/stub allocation, unwind-table registration, and post-load alternative/ftrace patching.
- Important symbols/config: `module_frob_arch_sections()` counts needed GOTs, function descriptors, and per-section stubs from relocation sections and reserves prepend space via `arch_mod_section_prepend()`; relocation encoding helpers (`reassemble_14/16a/17/21/22`, `lrsel`, `rrsel`, etc.) translate ELF relocation values into PA instruction fields; `get_stub()` emits 32-bit or 64-bit PLT-like branch veneers; `apply_relocate_add()` is the core relocator for both 32-bit and 64-bit; 64-bit paths also use `get_got()` and `get_fdesc()`.
- Dependencies: depends on ELF relocation types specific to PA-RISC, module memory layout (`me->mem[MOD_TEXT]`), unwind infrastructure, alternatives, and optionally dynamic ftrace relocation of `FTRACE_CALLSITE_SECTION`.
- Integration role: this file is the ABI-critical bridge between ELF module objects and executable in-kernel code/data. It handles PA-RISC-specific calling conventions, PC-relative reach limits, GOT/OPD needs, and unwind metadata registration.
- Risks/study notes: comments explicitly note intentionally non-ABI-correct `SEGREL32` handling for unwind use; relocation reach is strictly checked with `CHECK_RELOC()` and can fail module load; stub placement is per-section to reduce branch distance; 64-bit code distinguishes local direct branches, millicode (`"$$"` symbols), and GOT-based external calls; `module_finalize()` compacts symbol tables by dropping local `.L*` symbols and patches `.altinstructions` after relocation.
