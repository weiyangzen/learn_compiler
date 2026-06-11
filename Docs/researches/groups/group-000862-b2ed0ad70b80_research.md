## `sources/bpf-next/arch/riscv/mm/physaddr.c`
- Purpose: RISC-V MM helpers for virtual/physical address translation, with kernel-space boundary checks before using the raw VA->PA conversion.
- Important symbols: `__virt_to_phys()` warns on non-linear/non-kernel mappings via `WARN`; `__phys_addr_symbol()` enforces kernel-image-only use with `VIRTUAL_BUG_ON`; `linear_mapping_va_to_pa()` / `linear_mapping_pa_to_va()` require `kernel_map.va_pa_offset`.
- Dependencies: relies on `kernel_map`, `is_linear_mapping()`, `is_kernel_mapping()`, `__va_to_pa_nodebug()`, and page/section architecture headers; all four helpers are exported.
- Integration/risk/study notes: these are core arch hooks used by generic kernel code and possibly modules; misuse is detectable only in debug/assertion paths, and the linear-mapping helpers hard-fail if the mapping offset is unset.

## `sources/bpf-next/arch/riscv/mm/pmem.c`
- Purpose: architecture-specific persistent-memory cache maintenance for RISC-V.
- Important symbols: `arch_wb_cache_pmem()` and `arch_invalidate_pmem()` prefer `noncoherent_cache_ops.{wback,inv}` when `CONFIG_RISCV_NONSTANDARD_CACHE_OPS` is enabled, else fall back to `ALT_CMO_OP(CLEAN/INVAL, ...)` with `riscv_cbom_block_size`.
- Dependencies: uses `virt_to_phys()`, `asm/cacheflush.h`, `asm/dma-noncoherent.h`, and `libnvdimm` interfaces; both functions are GPL-exported.
- Integration/risk/study notes: behavior depends on runtime cache-op availability and alternative patching; correctness is tightly coupled to non-coherent DMA/cache semantics and PMEM durability expectations.

## `sources/bpf-next/arch/riscv/mm/ptdump.c`
- Purpose: debugfs-backed page-table dumper plus W+X mapping checker for RISC-V kernel and EFI address spaces.
- Important symbols/config: `struct pg_state` tracks contiguous mapping ranges; `pte_bits[]` formats PTE flags including `SVPBMT`, `NAPOT`, and software bits; `ptdump_walk()`, `ptdump_show()`, and `ptdump_check_wx()` are the main walkers; `ptdump_init()` populates address markers and registers `kernel_page_tables` and optional `efi_page_tables`.
- Dependencies: generic `ptdump` walker API, `debugfs`, `seq_file`, EFI, KASAN, sparsemem/vmemmap, and arch globals like `kernel_map`, `pgtable_l4_enabled`, `pgtable_l5_enabled`.
- Integration/risk/study notes: output stability depends on config and runtime paging mode; `note_page()` coalesces ranges based on protection/level/marker boundaries, so formatting logic matters as much as traversal; W+X detection is informational but security-relevant.

## `sources/bpf-next/arch/riscv/mm/tlbflush.c`
- Purpose: local and remote TLB invalidation implementation for RISC-V, covering whole-mm, range, page, kernel, hugepage, and deferred-batch flushes.
- Important symbols/config: `has_svinval()` gates use of `SINVAL_VMA` plus `SFENCE_*`; `tlb_flush_all_threshold` switches range flushing to full flush; `__flush_tlb_range()` chooses local flush, SBI remote fence, or IPIs; `flush_tlb_range()` adjusts hugepage stride and handles `SVNAPOT`.
- Dependencies: MM core, SMP/IPI helpers, `mmu_notifier`, SBI rfence support, ASID extraction via `cntx2asid()`, and RISC-V ISA feature detection.
- Integration/risk/study notes: correctness depends on cpumask targeting and ASID choice; range-vs-all threshold is performance-sensitive; hugepage/NAPOT handling is subtle because invalidation granularity must match privileged-arch rules.

## `sources/bpf-next/arch/riscv/net/Makefile`
- Purpose: build selection for the RISC-V BPF JIT.
- Important symbols/config: always builds `bpf_jit_core.o` when `CONFIG_BPF_JIT`; selects `bpf_jit_comp64.o` for `CONFIG_ARCH_RV64I=y`, else `bpf_jit_comp32.o`.
- Dependencies: tied directly to Kconfig-selected ISA width and BPF JIT enablement.
- Integration/risk/study notes: this is the architecture split point between RV32 and RV64 back ends; width mismatches here would be fatal because the source files emit different ABIs and instruction sets.

## `sources/bpf-next/arch/riscv/net/bpf_jit.h`
- Purpose: shared RISC-V BPF JIT definitions: register numbering, JIT context/data structures, instruction encoders, compressed-instruction helpers, extension-aware emitters, and backend function declarations.
- Important symbols/config: `rv_jit_context` tracks emitted insns, offsets, extable fixups, stack size, and arena/user VM bases; `emit()`/`emitc()` append 32-bit or compressed instructions; `rv_*` and `rvc_*` helpers encode raw instructions; `emit_*` wrappers opportunistically use RVC/ZBA/ZBB/ZACAS.
- Dependencies: generic BPF headers plus runtime extension checks via `riscv_has_extension_likely`; `__riscv_xlen` gates RV64-only helpers.
- Integration/risk/study notes: this header encodes much of the backend ABI and code-size policy; offset calculations use halfword counts (`u16 *insns`), so branch-range bugs are easy to introduce; compressed instruction eligibility checks are central to convergence in later passes.

## `sources/bpf-next/arch/riscv/net/bpf_jit_comp32.c`
- Purpose: RV32 BPF JIT backend translating BPF bytecode into RV32G machine code, including prologue/epilogue, ALU, loads/stores, calls, branches, endian ops, and limited atomics.
- Important symbols/config: `bpf2rv32` maps 64-bit BPF virtual regs onto pairs of 32-bit registers or stack slots; helpers like `bpf_get_reg64/32()` and `bpf_put_reg64/32()` materialize stacked regs; `emit_alu_*`, `emit_branch_*`, `emit_bpf_tail_call()`, and `emit_call()` carry most lowering logic.
- Dependencies: shared encoders from `bpf_jit.h`, BPF helper address resolution, verifier metadata such as `verifier_zext`, and kernel structures like `bpf_array` / `bpf_prog`.
- Integration/risk/study notes: the backend emulates 64-bit arithmetic using register pairs, so carry/borrow/shift correctness is the main study area; several ops are explicitly unsupported (`64-bit div/mod`, `8-byte atomics`), and unsupported opcodes return faults rather than silently miscompile.

## `sources/bpf-next/arch/riscv/net/bpf_jit_comp64.c`
- Purpose: RV64 BPF JIT backend with richer lowering support, exception-table fixups for probing loads/stores, trampolines, text patching, atomics, kfunc calls, arena support, and fentry/fexit plumbing.
- Important symbols/config: `regmap` defines BPF-to-RV64 register ABI; `emit_imm()` and `emit_addr()` handle variable/fixed-length constant materialization; `add_exception_handler()` builds per-program BPF extable entries; `__arch_prepare_bpf_trampoline()` emits tracing trampolines; feature probes advertise support for kfunc, ptr_xchg, arena, percpu, fsession.
- Dependencies: generic BPF JIT/trampoline infrastructure, RISC-V text patching, CFI hashes, stop_machine/text mutex infrastructure, exception-table format, and runtime ISA extensions like `ZACAS`, `ZBA`, `ZBB`.
- Integration/risk/study notes: this file mixes normal JIT compilation with live patchable call sites and trampoline generation, so code-size stability and exact offsets are critical; extable fixup packing (`BPF_FIXUP_*`) is ABI-like and sensitive to layout assumptions; arena/probe modes add alternate addressing paths that are easy to miss during review.

## `sources/bpf-next/arch/riscv/net/bpf_jit_core.c`
- Purpose: common JIT orchestration for RISC-V BPF programs: iterative sizing, image allocation, final emission, finalization, text copy/invalidate, and JIT memory cleanup.
- Important symbols/config: `NR_JIT_ITERATIONS` bounds convergence attempts; `build_body()` iterates `bpf_jit_emit_insn()` and records offsets; `bpf_int_jit_compile()` performs sizing passes, allocates packed RW/RX images plus extable space, finalizes, and publishes `prog->bpf_func`.
- Dependencies: backend-specific `bpf_jit_build_prologue/epilogue()` and `bpf_jit_emit_insn()`, BPF arena VM helpers, CFI offsetting, packed JIT image alloc/finalize APIs, and text patching mutexes.
- Integration/risk/study notes: convergence depends on compressed-vs-uncompressed branch shrinking and call encoding choices; error paths distinguish between main-program and subprog extra-pass flows; packed-image finalize semantics are important because some frees occur on partially finalized images.

## `sources/bpf-next/arch/riscv/purgatory/Makefile`
- Purpose: builds the standalone RISC-V `purgatory.ro` object used by kexec, plus a check-only linked image to detect unresolved symbols.
- Important symbols/config: assembles a custom object list from kernel/lib sources; strips profile/FTRACE/stack protector/CFI/PIE/SCS flags; sets `PURGATORY_CFLAGS` for `-mcmodel=medany`, freestanding, no BSS-zeroing, no stack protector, and minimal debug; builds both `purgatory.ro` (`-r`) and `purgatory.chk` (full link check).
- Dependencies: reuses source from generic lib and arch/riscv/lib; tied to `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY` and optional KASAN gating of string routines.
- Integration/risk/study notes: this makefile is ABI/toolchain-sensitive because purgatory must run outside normal kernel runtime assumptions; the extra `purgatory.chk` target is the key safeguard against unresolved symbols hidden by relocatable linking.

## `sources/bpf-next/arch/riscv/purgatory/entry.S`
- Purpose: assembly entry point for purgatory, setting up a small stack, preserving boot arguments, calling `purgatory()`, then jumping into the next kernel.
- Important symbols: `purgatory_start` initializes `sp` from `.Lstack`, saves hartid/FDT in `s0`/`s1`, calls `purgatory`, then loads `riscv_kernel_entry` and jumps to it; `riscv_kernel_entry` lives in `.data`.
- Dependencies: relies on C symbol `purgatory()` and an externally patched `riscv_kernel_entry` value.
- Integration/risk/study notes: this is tiny but ABI-critical; register preservation of `a0/a1` into saved regs is the handoff contract to the next image.

## `sources/bpf-next/arch/riscv/purgatory/kexec-purgatory.S`
- Purpose: packages the linked purgatory blob as binary data in the kernel image and exposes its size.
- Important symbols: `kexec_purgatory` is an `.incbin` of `arch/riscv/purgatory/purgatory.ro`; `kexec_purgatory_size` exports the blob length.
- Dependencies: assumes the purgatory build already produced `purgatory.ro`.
- Integration/risk/study notes: this is binary-tooling glue; correctness is entirely about section contents and exact size accounting.

## `sources/bpf-next/arch/riscv/purgatory/purgatory.c`
- Purpose: runtime integrity check for the kexec transition image.
- Important symbols: `purgatory_sha256_digest` and `purgatory_sha_regions[]` live in `.kexec-purgatory`; `verify_sha256_digest()` hashes all configured regions and compares against the expected digest; `purgatory()` loops forever on mismatch.
- Dependencies: generic purgatory SHA256 support, `linux/purgatory.h`, and linked-in crypto/string routines.
- Integration/risk/study notes: this is intentionally austere; any structure-layout or region-population mismatch breaks boot by design, which is the intended tamper-detection behavior.

## `sources/bpf-next/arch/riscv/tools/relocs_check.sh`
- Purpose: architecture wrapper around the generic relocation checker for RISC-V `vmlinux`.
- Important symbols/config: requires `objdump`, `nm`, and `vmlinux` args; filters generic output to tolerate only `R_RISCV_RELATIVE` and `R_RISCV_NONE`; warns with a line count otherwise.
- Dependencies: shell, generic `scripts/relocs_check.sh`, and toolchain relocation naming.
- Integration/risk/study notes: the accepted-relocation allowlist is the whole point; any new legitimate relocation type needs updating here or builds will warn.

## `sources/bpf-next/arch/s390/Kbuild`
- Purpose: top-level s390 arch subdirectory build list.
- Important symbols/config: always builds `kernel/`, `mm/`, `crypto/`, `net/`; conditionally includes `kvm/`, `hypfs/`, `appldata/`, `pci/`, and `purgatory/`; marks `boot` and `tools` as cleanable subdirs.
- Dependencies: directly driven by architecture Kconfig symbols.
- Integration/risk/study notes: this is the coarse-grained inclusion map; `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY` is what pulls in s390 purgatory support.

## `sources/bpf-next/arch/s390/Kconfig`
- Purpose: main s390 architecture configuration, capability selection, CPU generation/tuning choices, memory model, virtualization, crash/kexec support, and architecture-specific subsystems.
- Important symbols/config: `config S390` selects a very large set of generic kernel capabilities; processor choice is `MARCH_Z10` through `MARCH_Z17` with separate `TUNE_*`; notable support toggles include `ARCH_SUPPORTS_KEXEC*`, `RANDOMIZE_BASE`, `KERNEL_IMAGE_BASE`, `NUMA`, `EXPOLINE`, and `S390_GUEST`.
- Dependencies: tightly coupled to compiler capability tests (`cc-option`, GCC/Clang version guards), feature submenus, and external Kconfig files (`livepatch`, `hz`, `kvm`).
- Integration/risk/study notes: this file defines the architecture contract with generic kernel code; compiler-version predicates are nontrivial and affect codegen features like stack protector, asm operands, and expolines.

## `sources/bpf-next/arch/s390/Kconfig.debug`
- Purpose: s390-specific debug options.
- Important symbols/config: `EARLY_PRINTK` is always enabled; optional `DEBUG_ENTRY`, `STRICT_MM_TYPECHECKS`, and `CIO_INJECT` depend on debug-related configs.
- Dependencies: `DEBUG_KERNEL`, `DEBUG_FS`, and low-level entry/CIO implementations elsewhere.
- Integration/risk/study notes: small file, but these toggles explicitly trade performance/code quality for diagnostics and stricter checking.

## `sources/bpf-next/arch/s390/Makefile`
- Purpose: architecture-wide build flags and boot/prepare targets for s390.
- Important symbols/config: sets ELF mode (`elf64_s390`), PIC defaults, decompressor-specific flags, minimum machine tuning flags from `CONFIG_MARCH_*`, optional expoline/hotpatch/FTRACE integration, stack-protector flags, and targets such as `bzImage`, `zfcpdump`, and `vdso_prepare`.
- Dependencies: compiler/assembler/linker feature tests, Kconfig-selected march/mtune/expoline options, and boot/syscall/tool subtrees.
- Integration/risk/study notes: this file is heavily toolchain-sensitive; it also defines the decompressor compilation environment, so mismatches here can break very early boot rather than normal kernel runtime.

## `sources/bpf-next/arch/s390/appldata/Makefile`
- Purpose: build rules for the Linux-z/VM Monitor Stream modules.
- Important symbols/config: `appldata_base.o` under `CONFIG_APPLDATA_BASE`; optional memory, OS, and network-statistics modules under their respective configs.
- Dependencies: the individual modules consume the exported base infrastructure from `appldata_base.c`.
- Integration/risk/study notes: simple aggregation file; the base module is the common runtime dependency for all others.

## `sources/bpf-next/arch/s390/appldata/appldata.h`
- Purpose: common constants, record IDs, sysctl IDs, and callback-registration interface for appldata modules.
- Important symbols: `struct appldata_ops` carries sysctl state, active flag, record metadata, callback, buffer, size, owner, and two-byte EBCDIC modification level; exports `appldata_register_ops()`, `appldata_unregister_ops()`, and `appldata_diag()`.
- Dependencies: list handling, sysctl, module ownership, and DIAG transport in the base implementation.
- Integration/risk/study notes: record numbers and struct layouts are externally consumed by z/VM tooling, so they behave like a binary protocol surface.

## `sources/bpf-next/arch/s390/appldata/appldata_base.c`
- Purpose: shared appldata runtime: sysctl registration, periodic sampling timer, workqueue dispatch, DIAG 0xDC call wrapper, and dynamic module registration.
- Important symbols/config: `appldata_timer`, `appldata_wq`, and `appldata_ops_list` form the runtime core; `appldata_diag()` builds a parameter list and issues `appldata_asm`; sysctl handlers manage timer, interval, and per-module enable/disable state; `appldata_register_ops()` creates per-module sysctls.
- Dependencies: vtimer APIs, workqueues, sysctl/proc handlers, module refcounting, `asm/appldata.h`, and z/VM DIAG support.
- Integration/risk/study notes: module lifetime management is the main subtlety, especially around callbacks and workqueue execution; enabling/disabling collection also performs DIAG protocol actions, so failure handling matters.

## `sources/bpf-next/arch/s390/appldata/appldata_mem.c`
- Purpose: appldata producer for memory-management statistics.
- Important symbols: packed `struct appldata_mem_data` defines the binary record format; `appldata_get_mem_data()` fills page I/O, swap, allocation/fault, RAM, cache, and swap totals; `ops` registers record ID `APPLDATA_RECORD_MEM_ID`.
- Dependencies: VM event counters, `si_meminfo()`, `si_swapinfo()`, node page state helpers, and appldata base registration.
- Integration/risk/study notes: the packed record is externally consumed and version-sensitive; comments explicitly warn that format changes require product/version coordination.

## `sources/bpf-next/arch/s390/appldata/appldata_net_sum.c`
- Purpose: appldata producer for aggregate network statistics across all interfaces in `init_net`.
- Important symbols: packed `struct appldata_net_sum_data`; `appldata_get_net_sum_data()` iterates `for_each_netdev_rcu`, sums `rtnl_link_stats64`, and records interface count plus timestamp; `ops` uses `APPLDATA_RECORD_NET_SUM_ID`.
- Dependencies: netdevice core, RCU, `dev_get_stats()`, and appldata base APIs.
- Integration/risk/study notes: aggregation is namespace-specific (`init_net` only) and externally ABI-visible via the packed record.

## `sources/bpf-next/arch/s390/appldata/appldata_os.c`
- Purpose: appldata producer for OS/process/load/CPU-time statistics, including per-CPU samples.
- Important symbols: packed `struct appldata_os_per_cpu` and flexible-array `struct appldata_os_data`; `appldata_get_os_data()` fills load averages, runnable/iowait/thread counts, and per-CPU `kcpustat`; it may update `ops.size` dynamically when online CPU count changes.
- Dependencies: scheduler/loadavg/cpustat APIs, `for_each_online_cpu()`, appldata DIAG calls, and base registration.
- Integration/risk/study notes: dynamic record resizing while active is the unusual part; the code restarts/stops DIAG collection around size changes, which is protocol-sensitive and failure-prone if consumers assume fixed-size records.

## `sources/bpf-next/arch/s390/boot/Makefile`
- Purpose: build system for the s390 early boot/decompressor image and final `bzImage`.
- Important symbols/config: disables sanitizers/instrumentation; forces minimum boot architecture `-march=z10`; builds a custom early-boot object set, compressed `vmlinux.bin` variants, symbol/info blobs, and `piggy.o`; compares `.boot.data` and `.boot.preserved.data` sections between `vmlinux` and boot `vmlinux`.
- Dependencies: top-level s390 make variables, objcopy/compression rules, postlink-generated `relocs.S`, and linker script `vmlinux.lds`.
- Integration/risk/study notes: section-compare rules are the notable safety check ensuring preserved boot sections match the main kernel; boot tooling is tightly coupled to exact ELF/binary section handling.

## `sources/bpf-next/arch/s390/boot/als.c`
- Purpose: early boot check that required architectural facilities are present on the current s390 machine.
- Important symbols: `als[]` encodes required facility bits; `print_missing_facilities()` prints missing facility numbers in decimal while keeping output line-bounded; `verify_facilities()` calls `__stfle()` and halts via `facility_mismatch()` if requirements are unmet.
- Dependencies: facility bitmaps, CPU ID helpers, low-level boot printing, and `disabled_wait()`.
- Integration/risk/study notes: this is early hardware gating; message formatting is handcrafted because normal runtime infrastructure is unavailable.

## `sources/bpf-next/arch/s390/boot/alternative.c`
- Purpose: boot-time wrapper around the regular s390 alternatives implementation, adding early-debug command-line parsing.
- Important symbols: includes `../kernel/alternative.c` directly; `alt_debug_setup()` parses `debug-alternative=` syntax into facility/feature/spec debug masks via `alt_debug_all()`, `alt_debug_modify()`, and `alt_debug_parse()`.
- Dependencies: the real alternatives logic lives in the included kernel file; this boot file provides the `a_debug` hook via `boot_debug`.
- Integration/risk/study notes: only the debug-control surface is visible here; parsing supports ranges and negation, which is useful for targeted bring-up when alternative patching misbehaves.

## `sources/bpf-next/arch/s390/boot/boot.h`
- Purpose: central early-boot interface/header for the s390 boot loader, decompressor, and setup code.
- Important symbols: `struct vmlinux_info` describes key linked-image offsets/sizes; declares numerous early-boot services for physmem, IPL reporting, command-line parsing, facility checks, randomization, paging setup, and printing; defines `boot_*` log macros and address translation helpers like `__kernel_va()`/`__kernel_pa()`.
- Dependencies: low-level s390 types, physmem enums, stacktrace/printk support, and many boot-global symbols emitted by linker scripts or other boot objects.
- Integration/risk/study notes: this header is effectively the boot subsystem ABI; the address-conversion macros encode KASLR/identity/absolute-lowcore assumptions that recur throughout early boot.

## `sources/bpf-next/arch/s390/boot/clz_ctz.c`
- Purpose: boot build wrapper for generic count-leading/trailing-zero helpers.
- Important symbols: directly includes `../../../../lib/clz_ctz.c`.
- Dependencies: implementation is elsewhere; this file only reuses it in the decompressor/boot build context.
- Integration/risk/study notes: behavior is opaque from this prompt beyond “generic helper reused in boot.”

## `sources/bpf-next/arch/s390/boot/cmdline.c`
- Purpose: boot build wrapper for the generic command-line parser implementation.
- Important symbols: directly includes `../../../lib/cmdline.c`.
- Dependencies: generic library source, compiled under boot-specific flags/environment.
- Integration/risk/study notes: study this only as a build inclusion point; logic is not visible here.

## `sources/bpf-next/arch/s390/boot/ctype.c`
- Purpose: boot build wrapper for generic character-type helpers.
- Important symbols: directly includes `../../../lib/ctype.c`.
- Dependencies: generic lib implementation compiled for early boot.
- Integration/risk/study notes: no local logic; relevance is that boot code avoids separate runtime library linkage.

## `sources/bpf-next/arch/s390/boot/decompressor.c`
- Purpose: wrapper around the chosen kernel decompressor for s390 early boot.
- Important symbols/config: selects `BOOT_HEAP_SIZE` based on compression format; includes the relevant `decompress_*` implementation by config; `mem_safe_offset()` exposes safe memory after the decompressor heap; `deploy_kernel()` inflates `_compressed_start.._compressed_end` into the output buffer; `decompress_error()` panics early.
- Dependencies: compression-specific generic sources, boot logging/debug, and linker-provided compressed image symbols.
- Integration/risk/study notes: heap sizing is format-specific and critical; error handling deliberately uses boot panic paths because partial decompression cannot be recovered from.

## `sources/bpf-next/arch/s390/boot/decompressor.h`
- Purpose: minimal interface for boot decompression helpers.
- Important symbols/config: declares `mem_safe_offset()` and `deploy_kernel()` unless `CONFIG_KERNEL_UNCOMPRESSED`.
- Dependencies: consumed by other boot code that manages placement and decompression.
- Integration/risk/study notes: simple conditional API surface keyed on compression mode.

## `sources/bpf-next/arch/s390/boot/ebcdic.c`
- Purpose: boot build wrapper for the regular s390 EBCDIC conversion code.
- Important symbols: directly includes `../kernel/ebcdic.c`.
- Dependencies: real logic is elsewhere.
- Integration/risk/study notes: inclusion implies boot-time command-line/data handling needs the same EBCDIC helpers as the main kernel.

## `sources/bpf-next/arch/s390/boot/head.S`
- Purpose: primary s390 boot assembly: IPL loader path, normal startup, lowcore/PSW initialization, facility verification, and program-check handler setup.
- Important symbols: `ipl_start` handles classic IPL paths and VM reader loading; `startup_normal` switches to 64-bit mode, initializes lowcore/control regs/timers/stack, sets new PSWs, and calls `sclp_early_setup_buffer`, `verify_facilities`, and `startup_kernel`; `startup_pgm_check_handler` captures register state into `pt_regs` and invokes `do_pgm_check`.
- Dependencies: lowcore layout constants, SCLP, facility checks, `head_kdump.S`, and many boot C helpers.
- Integration/risk/study notes: this is the architectural entry ABI and contains multiple legacy boot paths; lowcore/PSW setup is extremely sensitive to offsets and exact instruction sequencing.

## `sources/bpf-next/arch/s390/boot/head_kdump.S`
- Purpose: kdump-specific early boot/relocation logic for s390.
- Important symbols/config: with `CONFIG_CRASH_DUMP`, `startup_kdump` checks whether the relocated kernel is already in place, copies a small data mover to low memory and reserved memory, swaps the new image into place page-by-page, then restarts into `startup`; without crash-dump support it enters disabled wait forever.
- Dependencies: uses `sigp` architecture switching, position-independent assembly, and shared `startup` entry from `head.S`.
- Integration/risk/study notes: relocation is intentionally self-contained and PIC; page-copy choreography is the main study area because it must safely replace the old image while executing.

## `sources/bpf-next/arch/s390/boot/install.sh`
- Purpose: fallback `make install` helper for s390 kernels.
- Important symbols: warns that `${INSTALLKERNEL}` is unavailable, rotates old `vmlinuz-$1` / `System.map-$1`, copies new image and map into the target path.
- Dependencies: plain shell/coreutils.
- Integration/risk/study notes: intentionally minimal; no bootloader integration beyond file placement.

## `sources/bpf-next/arch/s390/boot/ipl_data.c`
- Purpose: emits the on-disk/in-image IPL lowcore used for direct s390 boot loading.
- Important symbols: `struct ipl_lowcore` mirrors the lowcore region layout; `ipl_lowcore` in `.ipldata` contains initial PSW, the chained CCW program to read the rest of the boot image, disabled-wait new PSWs, and a special `svc_old_psw` pointing at `jump_to_kernel` for GDB symbol discovery.
- Dependencies: CCW command definitions, PSW layout, lowcore constants, and linker section placement.
- Integration/risk/study notes: this is effectively boot-image binary ABI; the comments explicitly note file-utility detection and IPL loader expectations, so byte-level layout stability matters.

## `sources/bpf-next/arch/s390/boot/ipl_parm.c`
- Purpose: manages stored IPL parameter blocks, early command-line assembly/parsing, facility overrides, and several preserved boot-state knobs.
- Important symbols/config: `parmarea` seeds the default command line; preserved globals include `zlib_dfltcc_support`, `ipl_block`, `__kaslr_enabled`, and `cmma_flag`; `store_ipl_parmblock()` uses `diag 0x308`; `setup_boot_command_line()` merges `parmarea` with IPL-provided data; `parse_boot_command_line()` handles `mem`, `vmalloc`, `dfltcc`, `facilities`, `debug-alternative`, `nokaslr`, `cmma`, `earlyprintk`, `bootdebug`, `loglevel`, and related flags.
- Dependencies: extensive boot headers plus EBCDIC conversion, facility bitmaps, UV/protected-virtualization checks, command-line parsing helpers, and IPL block format helpers.
- Integration/risk/study notes: this is the policy layer for early boot parameters; facility override parsing can deliberately clear required features and then revalidate them, and preserved-section globals imply this file participates in handoff across decompression/relocation stages.
