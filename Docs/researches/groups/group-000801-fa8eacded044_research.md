## `sources/bpf-next/arch/parisc/Makefile`
Architecture kbuild glue for PA-RISC: selects `KBUILD_IMAGE`, `LD_BFD`, default defconfigs, compiler triples, per-CPU `-march/-mschedule` tuning, module/kernel CFLAGS, and install/boot targets like `bzImage`, `vmlinuz`, `palo`, and `lifimage`. It depends on core kbuild helpers, `arch/parisc/boot`, VDSO sub-builds, and the external `palo` tool; main risks are silent cross-toolchain autodetection, 64-bit builds needing 32-bit tools for VDSO/compat, and the explicit `vdso_prepare` hack that works around a build-order cycle.

## `sources/bpf-next/arch/parisc/boot/Makefile`
Small boot-image Makefile that turns `vmlinux` or `compressed/vmlinux` into `image`/`bzImage` via `objcopy`, and delegates compressed-image creation to the `compressed` subdir. Its integration role is to bridge the top-level arch build to the bootloader payload format; study the `CONFIG_KERNEL_UNCOMPRESSED` switch because it changes whether the boot image wraps raw `vmlinux` or the self-extracting binary.

## `sources/bpf-next/arch/parisc/boot/compressed/Makefile`
Builds the self-extracting bootloader image from `head.o`, `real2.o`, `firmware.o`, `misc.o`, and `piggy.o`, with `sizes.h` generated from `nm` output and compression selected by `suffix-y`. It depends on `LIBGCC`, per-codec kbuild helpers, and an unseen `vmlinux.scr`; main risks are that boot address math and `sizes.h` symbols must stay consistent with the linker script, and the binary-wrapper `piggy.o` path is compression-format sensitive.

## `sources/bpf-next/arch/parisc/boot/compressed/firmware.c`
Thin wrapper that pulls `../../kernel/firmware.c` into the compressed bootloader build. Integration is purely reuse; substantive behavior is in the included file, so study that source for firmware-width handling and early-console support.

## `sources/bpf-next/arch/parisc/boot/compressed/head.S`
Early decompressor entrypoint: clears/records the wide-mode PSW bit, zeros `sr4`-`sr7`, clears BSS, initializes `%dp`, preserves `palo` arguments, calls `decompress_kernel`, then tail-returns into the decompressed kernel entry. It depends on `sizes.h`, `assembly.h`, page/PSW/PDC headers, and the `palo` boot ABI; risks are all early-boot ones: BSS bounds, GP setup, stack placement, and 32/64-bit PSW transitions must remain exact.

## `sources/bpf-next/arch/parisc/boot/compressed/misc.c`
Runtime for the decompressor: provides local `mem*`/`printf`/`error` helpers, binds in selected decompressor backends, decompresses `input_data`, parses the resulting ELF `PT_LOAD` segments into final physical destinations, flushes caches, and returns the kernel entry address. It depends on PDC console output, `sizes.h`, linker-provided symbols, and lib decompressor sources; key risks are hand-rolled libc behavior, the 1GB artificial bootloader memory cap, the unaligned `output_len` workaround, and the fact that only basic ELF load-segment handling is implemented.

## `sources/bpf-next/arch/parisc/boot/compressed/real2.S`
Wrapper that reuses `../../kernel/real2.S` in the bootloader build. Integration is by inclusion only; real-mode behavior must be studied in the included kernel assembly.

## `sources/bpf-next/arch/parisc/boot/compressed/vmlinux.lds.S`
Linker script for the compressed bootloader: fixes the load base, emits the decompressor head first, places the compressed payload, then forces boot code/data/BSS above the eventual extracted kernel area using `SZ_end`, `SZparisc_kernel_start`, and `KERNEL_BINARY_TEXT_START`. It is ABI/binary critical; risks are overlap bugs, 64-bit section quirks, and the explicit discard list for dynamic/unwind sections.

## `sources/bpf-next/arch/parisc/defpalo.conf`
Generic sample `palo` config that builds `lifimage`, names `vmlinuz` as the recovery kernel, and shows ramdisk/NFS/disk-root command-line templates. Its role is operational rather than code-level; the main study note is that users must customize root/initrd settings before a produced image is bootable.

## `sources/bpf-next/arch/parisc/include/asm/Kbuild`
Header export/build metadata: marks `syscall_table_32.h` and `syscall_table_64.h` as generated and aliases several headers to generic implementations. Integration is with the exported-UAPI/generated-header pipeline; risk is mostly build-order correctness.

## `sources/bpf-next/arch/parisc/include/asm/alternative.h`
Defines the PA-RISC alternative-instruction format and emission macros. Important symbols are `struct alt_instr`, `ALT_COND_*`, `INSN_PxTLB`, `INSN_NOP`, and the `ALTERNATIVE` / `ALTERNATIVE_CODE` emitters that populate `.altinstructions`; this is a binary contract with runtime patching code, so record layout and condition semantics are the key risk.

## `sources/bpf-next/arch/parisc/include/asm/asm-offsets.h`
Single include shim for `<generated/asm-offsets.h>`. Its integration role is assembly/C structure-offset synchronization, with build-generation order the only real concern.

## `sources/bpf-next/arch/parisc/include/asm/asmregs.h`
Assembler register-alias definitions for general, space, floating-point, and control registers, plus ABI names like `arg0`, `sp`, and `ret0`. It is foundational include material for assembly sources; risk is low, but any alias change is effectively an assembly ABI change.

## `sources/bpf-next/arch/parisc/include/asm/assembly.h`
Central PA-RISC assembly macro library: frame sizes, load/store aliases by word size, physical/virtual translation helpers, shift/extract/deposit safety wrappers, `load32`, `loadgp`, register-save/restore blocks, `virt_map`, and an exception-table emitter. It integrates into boot, trap, and low-level asm everywhere; study width-dependent macros carefully because many deliberately clobber fixed registers and encode PA1.1/PA2.0 quirks.

## `sources/bpf-next/arch/parisc/include/asm/atomic.h`
Implements `atomic_t` and `atomic64_t` using IRQ-disabled hashed spinlocks instead of hardware atomics. Key pieces are `ATOMIC_HASH`, `__atomic_hash`, `_atomic_spin_lock_irqsave`, and the generated add/sub/bitwise APIs; the main risk is scalability and contention, especially on SMP, since correctness relies on lock hashing rather than LL/SC or CAS.

## `sources/bpf-next/arch/parisc/include/asm/barrier.h`
Memory-ordering layer built around `sync`, optionally patched to `nop` via `ALTERNATIVE`, plus custom acquire-load and release-store inline asm for scalar sizes. It underpins atomics and MM updates; risk is semantic: on UP many barriers collapse to compiler barriers, so callers must choose the correct generic or SMP flavor.

## `sources/bpf-next/arch/parisc/include/asm/bitops.h`
Provides locked bit set/clear/test operations using the same hashed-lock scheme as atomics, and PA-specific inline asm for fast `__ffs` and `fls`. It integrates with generic bitmap and scheduler code; risks are mutation-side lock overhead and the fragility of the branchless PA asm sequences.

## `sources/bpf-next/arch/parisc/include/asm/bug.h`
PA `BUG()`/`WARN()` implementation using `break` instructions and optional `__bug_table` metadata records, with relative-pointer support when configured. This is binary-interface code for trap decoding and bug-table walking; the main risk is keeping emitted table layout synchronized with `struct bug_entry`.

## `sources/bpf-next/arch/parisc/include/asm/cache.h`
Defines cacheline sizes, DMA alignment, cache/TLB helper declarations, cache-info globals, and alternative-patched low-level ops like `pdtlb`, `pitlb`, `asm_io_fdc`, and `asm_syncdma`. It integrates into MM and DMA paths; key risk is that runtime-patched no-op behavior must exactly match detected hardware capabilities.

## `sources/bpf-next/arch/parisc/include/asm/cacheflush.h`
Public cache-flush API surface for PA-RISC, including local/global flush declarations, `flush_icache_range`, vmap flush hooks, and dcache/icache page helpers. It depends on TLB and MM headers plus out-of-line asm implementations; risk centers on VIPT aliasing and the expensive whole-cache fallbacks for vmap ranges.

## `sources/bpf-next/arch/parisc/include/asm/cachetype.h`
Hard-codes `cpu_dcache_is_aliasing()` to `true`. Its integration role is to force generic MM/cache code down the conservative alias-safe path.

## `sources/bpf-next/arch/parisc/include/asm/checksum.h`
Contains PA-optimized checksum helpers, especially `csum_tcpudp_nofold()` and a large inline-asm `csum_ipv6_magic()` for 32/64-bit. This is performance-sensitive networking ABI glue; the risk is that carry-chain or register-order changes can silently corrupt checksums.

## `sources/bpf-next/arch/parisc/include/asm/cmpxchg.h`
Front-end macros for `xchg`/`cmpxchg` that dispatch by operand size to lib routines (`__xchg8/32/64`, `__cmpxchg_u8/u16/u32/u64`) and expose local variants. It integrates with atomics, futexes, and lock code; unsupported sizes intentionally fail late, so type/size discipline is important.

## `sources/bpf-next/arch/parisc/include/asm/compat.h`
Defines 32-bit compat ABI types and layouts for parisc, including `compat_stat`, `compat_sigcontext`, and SysV IPC structs, plus `is_compat_task()`. This header is ABI-critical for 32-bit userspace on 64-bit kernels; packed sizes and field widths are the main study area.

## `sources/bpf-next/arch/parisc/include/asm/compat_ucontext.h`
Defines 32-bit `ucontext` as seen from a 64-bit kernel, including an explicit pad before `compat_sigcontext`. Integration is with signal delivery/return; the inline FIXME highlights alignment sensitivity.

## `sources/bpf-next/arch/parisc/include/asm/current.h`
Implements `current` by reading `cr30`. This is tiny but central low-level ABI: the kernel’s task pointer lives in that control register.

## `sources/bpf-next/arch/parisc/include/asm/delay.h`
Busy-wait delay support: inline `__delay`, external calibrated `__udelay`, and a guarded `udelay()` wrapper that rejects huge compile-time constants. Its correctness depends on out-of-line calibration logic not shown here.

## `sources/bpf-next/arch/parisc/include/asm/dma-mapping.h`
Minimal arch DMA API hook exposing the chosen `hppa_dma_ops`. Integration is with the generic DMA-mapping layer; behavior lives in the selected ops table.

## `sources/bpf-next/arch/parisc/include/asm/dma.h`
Legacy ISA-style DMA definitions and compatibility stubs. It exports constants, residue computation, enable/disable paths gated by `CONFIG_SUPERIO`, and many no-op setters so legacy drivers compile; the main risk is that much of this interface is effectively nonfunctional on modern PA systems.

## `sources/bpf-next/arch/parisc/include/asm/dwarf.h`
Simple assembler-side aliases for `.cfi_*` directives. It exists to keep assembly unwind annotations readable and portable across parisc asm files.

## `sources/bpf-next/arch/parisc/include/asm/eisa_bus.h`
Prototype-only interface for EISA IRQ mode configuration, enumeration, and EEPROM init. Integration is with PA EISA bus support elsewhere; no behavior is visible here.

## `sources/bpf-next/arch/parisc/include/asm/eisa_eeprom.h`
Packed structure layouts and bit constants for HP EISA EEPROM content, including slot, function, memory, IRQ, DMA, and port descriptors. This is hardware-layout ABI data; risks are undocumented fields, checksum ambiguity, and strict packing requirements.

## `sources/bpf-next/arch/parisc/include/asm/elf.h`
Main PA-RISC ELF ABI header: machine IDs, flags, relocations, function descriptor formats, personality setup, core-dump register copy rules, loader/VDSO auxv hooks, and platform constants like `ELF_ET_DYN_BASE`. It integrates with exec, binfmt_elf, modules, tracing, and toolchains; risks are pure ABI ones, especially around function descriptors and 32/64-bit personality switching.

## `sources/bpf-next/arch/parisc/include/asm/extable.h`
Defines the PA relative exception-table entry format with an extra `err_opcode` field, plus emitters for generic and `-EFAULT` fixups. It integrates with fault handling and user access helpers; risk is that fixup decoding depends on exact opcode/register conventions.

## `sources/bpf-next/arch/parisc/include/asm/fixmap.h`
Defines fixed-mapping layout below `__PAGE_OFFSET`, including tmpalias space for alias-safe page copying and fixmap slots for text poking and kexec. It is tightly coupled to page-table layout and assembly address-loading constraints; the hard `<4GB` and 4MB alias-bound assumptions are the notable risks.

## `sources/bpf-next/arch/parisc/include/asm/floppy.h`
Architecture-specific floppy support with virtual-DMA fallback, pseudo-DMA interrupt pumping, MMIO register accessors, DMA-buffer allocation, and mode selection between real DMA and PIO-like emulation. It integrates into the generic floppy driver; risks are old global-state design, IRQ-context byte pumping, and low-address/64KB DMA constraints.

## `sources/bpf-next/arch/parisc/include/asm/ftrace.h`
Declares PA ftrace integration points: `mcount`, `ftrace_function_trampoline`, `ftrace_caller`, `MCOUNT_INSN_SIZE`, and dynamic-ftrace hooks. It ties directly to the Makefile’s patchable-function-entry settings; instruction-size and caller-adjustment correctness are the main binary risks.

## `sources/bpf-next/arch/parisc/include/asm/futex.h`
Implements futex atomic ops with a hashed lock array (`lws_lock_start`) plus `get_user`/`put_user`, since PA has no native cmpxchg. Integration is with futex syscalls and the light-weight syscall lock scheme noted in comments; the main risk is lock-hash contention and keeping the hash rule in sync with assembly LWS code.

## `sources/bpf-next/arch/parisc/include/asm/grfioctl.h`
HP graphics/STI identifier constants for ioctl and userspace compatibility. This is ABI surface, not logic; value stability matters more than implementation detail.

## `sources/bpf-next/arch/parisc/include/asm/hardirq.h`
Defines per-CPU IRQ statistics (`irq_cpustat_t`) and helper macros like `inc_irq_stat()`. It integrates with IRQ accounting and debug/proc reporting; note the SMP-only fields and cacheline alignment.

## `sources/bpf-next/arch/parisc/include/asm/hardware.h`
Provides PA hardware taxonomy: `hp_hardware`, CPU type enum, MMIO register-block structs, and parisc device/driver bus prototypes. It is the semantic bridge between firmware-discovered hardware and the Linux device model; study the MMIO structs and CPU-version mapping because they are hardware contracts.

## `sources/bpf-next/arch/parisc/include/asm/hash.h`
Highly optimized multiply-by-golden-ratio hashing for PA without general integer multiply, including a very tuned 64-bit shift/add chain. It integrates through `HAVE_ARCH__HASH_32`/`HAVE_ARCH_HASH_64`; risk is mostly performance/correctness if compiler assumptions or scheduling barriers are disturbed.

## `sources/bpf-next/arch/parisc/include/asm/hugetlb.h`
Declares PA hugepage hooks like `set_huge_pte_at`, `huge_ptep_get_and_clear`, and access/WRPROTECT helpers, while reusing generic hugetlb code. Integration is straightforward; the study note is that actual flush/set semantics live out of line.

## `sources/bpf-next/arch/parisc/include/asm/io.h`
Core PA I/O API: physical-address GSC MMIO accessors, ioremap policy, PCI/EISA/BUG-backed port I/O selection, 64-bit MMIO declarations, repeated I/O helpers, and bus-address conversion helpers. It is central to every device driver; major risks are ordering/posting semantics, some accessors temporarily masking PSW bits, and runtime `BUG()` on unsupported legacy I/O paths.

## `sources/bpf-next/arch/parisc/include/asm/irq.h`
Defines PA IRQ numbering, CPU/GSC IRQ ranges, canonicalization, and allocation/affinity interfaces. Integration is with irqchip and CPU interrupt code; numbering changes with `CONFIG_GSC`, so consumers must not hard-code global ranges.

## `sources/bpf-next/arch/parisc/include/asm/irqflags.h`
Low-level interrupt enable/disable/save/restore using `ssm`, `rsm`, and `mtsm`, plus a config-guarded spinlock misuse trap. This underpins all local IRQ critical sections; risk is that saved flags are full PSW state, not a standalone IRQ mask token.

## `sources/bpf-next/arch/parisc/include/asm/jump_label.h`
PA static-branch implementation emitting a patch site (`nop` or `b,n`) plus a `__jump_table` entry with relative addresses and a key pointer. It integrates with generic jump-label runtime patching; record layout is binary-sensitive.

## `sources/bpf-next/arch/parisc/include/asm/kbdleds.h`
Defines default keyboard LED state, forcing NumLock on HIL keyboards. Integration is with VT keyboard defaults; behavior is purely config-driven.

## `sources/bpf-next/arch/parisc/include/asm/kexec.h`
Defines kexec address limits, page size, arch tag, and the PA-specific `kimage_arch` fields for initrd and cmdline. Integration is with kexec loading; the visible risk is that `crash_setup_regs()` is just a stub here.

## `sources/bpf-next/arch/parisc/include/asm/kfence.h`
Implements PA KFENCE page protection by toggling `_PAGE_PRESENT` in the kernel PTE and flushing the kernel TLB range, explicitly avoiding IPIs. It integrates with the debug allocator; key risk is assuming that local/non-IPI flush behavior is sufficient for KFENCE’s usage model.

## `sources/bpf-next/arch/parisc/include/asm/kgdb.h`
Defines KGDB breakpoint encodings, packet sizing, breakpoint count, and the register dump layout `parisc_gdb_regs`, plus `arch_kgdb_breakpoint()`. This is ABI-facing remote-debug glue; any field/value change affects GDB interoperability.

## `sources/bpf-next/arch/parisc/include/asm/kprobes.h`
Declares PA kprobe constants, instruction slot size (`MAX_INSN_SIZE`), per-probe arch state, and handler entry points. It integrates with kprobes and instruction-cache flushing; risks are limited slot width and the dependence on out-of-line single-step handlers.

## `sources/bpf-next/arch/parisc/include/asm/ldcw.h`
Wraps the PA `ldcw` primitive, enforces 16-byte lock alignment via `__ldcw_align()`, and exports `__lock_aligned` for SMP lock placement. This is foundational for spinlocks and semaphores; the alignment rule is the critical correctness hazard.

## `sources/bpf-next/arch/parisc/include/asm/led.h`
Defines LED bit meanings, chassis display model IDs, and the registration/LCD print API. Integration is with chassis LED/LCD drivers; the model IDs select very different hardware behaviors elsewhere.

## `sources/bpf-next/arch/parisc/include/asm/linkage.h`
Assembler linkage helpers adapted to PA syntax, including `ENTRY`, `ENTRY_CFI`, `ENDPROC_CFI`, and the special `ASM_NL` separator. It keeps asm symbol declarations uniform across files; the study note is that PA uses `!` as the line separator.

## `sources/bpf-next/arch/parisc/include/asm/mman.h`
PA-specific mmap policy hooks: reports MDWE unsupported and marks `MAP_STACK` regions `VM_GROWSUP` because PA userspace stacks grow upward. This is user-visible ABI behavior and easy to overlook when comparing to other Linux ports.

## `sources/bpf-next/arch/parisc/include/asm/mmu.h`
Minimal `mm_context_t` carrying `space_id` and `vdso_base`. It is the hardware-address-space payload attached to `mm_struct`.

## `sources/bpf-next/arch/parisc/include/asm/mmu_context.h`
Manages `space_id` allocation/free, context loading, and `switch_mm` / `activate_mm`, including programming special control registers when `CONFIG_TLB_PTLOCK` is enabled. This sits on the scheduler/MM hot path; SID lifetime and interrupt masking are the main correctness points.

## `sources/bpf-next/arch/parisc/include/asm/mmzone.h`
Sets `MAX_PHYSMEM_RANGES` to 4 for PA memory inventory. Integration is with boot-time physical memory description.

## `sources/bpf-next/arch/parisc/include/asm/module.h`
Arch-private module-loader state: GOT bookkeeping, function descriptor tables, stubs, and unwind sections. It integrates with PA module relocation code; study notes are loader-oriented and ABI-sensitive.

## `sources/bpf-next/arch/parisc/include/asm/page.h`
Core PA memory layout/types header: typed `pte_t`/`pgd_t`, virtual-physical translation helpers, kernel base constants, hugepage encodings, `PAGE0`, and page-copy/clear hooks. It is a root dependency for MM, boot, and asm; risks are that address constants and typed-entry encodings are assumed widely, including by linker scripts and early boot code.

## `sources/bpf-next/arch/parisc/include/asm/parisc-device.h`
Defines the PA bus `struct parisc_device` / `struct parisc_driver` wrappers around the generic device model, plus helper accessors and the parisc bus type export. Integration is with platform enumeration and driver binding; 64-bit PAT-specific fields are firmware-contract data.

## `sources/bpf-next/arch/parisc/include/asm/parport.h`
Stub implementation for `parport_pc_find_nonpci_ports()` returning 0. Its integration role is just satisfying `parport_pc` on PA without legacy probing.

## `sources/bpf-next/arch/parisc/include/asm/pci.h`
Host-bridge and PCI-core interface for PA: defines `pci_hba_data`, PA port-space encoding, `pci_port_ops`, `pci_bios_ops`, and renumbering/resource policies. It is central to PA PCI enumeration and IOMMU integration; risks are sparse bus numbering assumptions and the documented weak/slow characteristics of PIO versus MMIO.

## `sources/bpf-next/arch/parisc/include/asm/pdc.h`
Primary firmware interface header: global firmware mode/state, a large set of PDC call wrappers, firmware-width helpers, console I/O, reset/power hooks, rendezvous helpers, and PAT/legacy mode indicators. It integrates across boot, console, topology, time, cache, and error handling; firmware call conventions and width switching are the critical study areas.

## `sources/bpf-next/arch/parisc/include/asm/pdc_chassis.h`
Defines PDC chassis LED/logging protocol bits, direct status APIs, and preformatted messages like boot start, boot complete, panic, and HPMC/LPMC. This is firmware-protocol ABI data, so symbolic combinations matter exactly as encoded.

## `sources/bpf-next/arch/parisc/include/asm/pdcpat.h`
Large PAT-PDC extension header with command IDs, capability bits, returned structure layouts, helper macros, and prototypes for PAT cell/CPU/PD/IO/memory services. It integrates heavily with 64-bit PAT systems; the main risk is that these packed layouts and bit interpretations are firmware-defined and not forgiving of change.

## `sources/bpf-next/arch/parisc/include/asm/perf.h`
Legacy PA perf-device ioctl ABI and event/image selector constants for Onyx/Cuda interfaces. Integration is with an older platform perf driver/userspace pair; the numeric constants are externally visible.

## `sources/bpf-next/arch/parisc/include/asm/perf_event.h`
Minimal perf-event helper that seeds a synthetic caller register frame from an IP and current stack pointer. Integration is with generic perf callchain capture; only a subset of machine state is represented.

## `sources/bpf-next/arch/parisc/include/asm/pgalloc.h`
Page-table allocation/population helpers: `pgd_alloc`, `pmd_alloc_one`, `pud_populate`, and `pmd_populate_kernel`, with different GFP behavior for `init_mm`. Integration is with generic page-table construction; the physical-address encoding must match the `PxD_*` format from `pgtable.h`.

## `sources/bpf-next/arch/parisc/include/asm/pgtable.h`
Main PA page-table contract: geometry, PTE/PxD bit layouts, page protections, TLB purge serialization, cache-update hooks, swap encoding, and helpers for present/young/dirty/write/huge state. It is one of the most ABI-sensitive headers in the subset because TLB miss handlers and asm code depend on exact bit placement and address-encoding rules.

## `sources/bpf-next/arch/parisc/include/asm/prefetch.h`
Optional PA prefetch helpers using load-to-`%r0` idioms, with a PA1.1-specific null-prefetch avoidance path and PA2.0 `prefetchw` using `ldd`. Integration is with the generic prefetch API; generation differences are the key study note.

## `sources/bpf-next/arch/parisc/include/asm/processor.h`
Broad CPU/task ABI header: task-size/map-base policy, system/per-CPU info structs, `thread_struct`, userspace startup via `start_thread`, coherency detection, trap/interrupt prototypes, and CPU/driver init hooks. It integrates with exec, scheduling, SMP, traps, and platform init; the most important study point is `start_thread`, which codifies PA’s upward-growing stack ABI and register initialization rules.

## `sources/bpf-next/arch/parisc/include/asm/psw.h`
Defines PA PSW bit meanings, kernel/user preset PSWs, and `struct pa_psw`. It is a cross-cutting architectural ABI header; note especially the wide-bit numbering mismatch between stored PSW and `ssm/rsm` usage.

## `sources/bpf-next/arch/parisc/include/asm/ptrace.h`
Ptrace/register helpers: user-mode tests, IP/SP extraction, register queries, and register-value accessors over `struct pt_regs`. It integrates with ptrace, core dump, signals, and seccomp; the privilege bits encoded in `iaoq` are the main subtlety.

## `sources/bpf-next/arch/parisc/include/asm/ropes.h`
Chipset/IOMMU host-bridge definitions for SBA/LBA/IOC families, including resource-tracking structs, MMIO register offsets, device predicates, and IOSAPIC registration hooks. It integrates with PA PCI/IOMMU drivers; risks are hardware-layout sensitivity and performance-tuning knobs like delayed resource freeing.

## `sources/bpf-next/arch/parisc/include/asm/rt_sigframe.h`
Defines `struct rt_sigframe` and the rounded `PARISC_RT_SIGFRAME_SIZE`. This is direct signal-delivery ABI, so structure shape and alignment are the key notes.

## `sources/bpf-next/arch/parisc/include/asm/runway.h`
Small constant header for Runway bus status/debug register offsets. Integration is with low-level bus code.

## `sources/bpf-next/arch/parisc/include/asm/seccomp.h`
Seccomp arch-ID definitions for native and compat parisc/parisc64, including names and syscall counts. It integrates with seccomp/audit and is ABI-visible to userspace filters.

## `sources/bpf-next/arch/parisc/include/asm/sections.h`
Adds PA-specific section helpers on top of `asm-generic/sections.h`, notably `func_desc_t` for function descriptors and `__alt_instructions` bounds. Integration is with text patching, alternatives, and function-descriptor aware code.

## `sources/bpf-next/arch/parisc/include/asm/serial.h`
Defines the classic 16550 `BASE_BAUD`. Pure compatibility constant for serial drivers.

## `sources/bpf-next/arch/parisc/include/asm/shmparam.h`
Shared-memory alignment and coloring policy for PA’s VIPT caches: `SHMLBA` equals `PAGE_SIZE`, and `SHM_COLOUR` is 4MB. This is user-visible mmap/shm behavior and exists to prevent harmful aliasing.

## `sources/bpf-next/arch/parisc/include/asm/signal.h`
Thin wrapper around the UAPI signal header plus `sigcontext` for C consumers. Integration is straightforward; substantive ABI lives in the included headers.

## `sources/bpf-next/arch/parisc/include/asm/smp.h`
SMP declarations and constants: PDC rendezvous offsets, CPU-id mapping macros, IPI send hooks, and UP fallbacks. It integrates with AP boot and cross-CPU function calls; the raw CPU id source is `current_thread_info()->cpu`.

## `sources/bpf-next/arch/parisc/include/asm/socket.h`
Overrides `SOCK_NONBLOCK` because PA socket-type bits clash with the generic `O_NONBLOCK` value. This is a userspace ABI quirk, not an implementation detail.

## `sources/bpf-next/arch/parisc/include/asm/sparsemem.h`
Sets sparsemem geometry (`MAX_PHYSMEM_BITS = 39`, `SECTION_SIZE_BITS = 27`) and documents known PA physical layout patterns. Integration is with generic sparsemem sectioning.

## `sources/bpf-next/arch/parisc/include/asm/special_insns.h`
Inline wrappers for privileged/special instructions like `lpa`, `prober_user`, `mfctl`, `mtctl`, `mfsp`, and `mtsp`, with embedded exception-table fixups for faultable accesses. It integrates into MM, TLB, and fault-handling paths; the risks are register clobbers, exception-table format dependence, and subtle codegen branches like the constant-zero `mtsp` fast path.

## `sources/bpf-next/arch/parisc/include/asm/spinlock.h`
Implements PA spinlocks and rwlocks on top of `ldcw`, local IRQ masking, and a simple reader-counter/write-exclusive scheme. It integrates under most locking primitives; major risks are mandatory lock-word alignment, busy-wait fairness limits, and writer starvation in the rwlock design.
