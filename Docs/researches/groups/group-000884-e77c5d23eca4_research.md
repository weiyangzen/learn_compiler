## `sources/bpf-next/arch/sh/mm/tlbex_32.c`
Purpose: software TLB-miss fast path for SH32 MMU. Important symbols: `handle_tlbmiss()`, `FAULT_CODE_INITIAL`, `P3SEG/P3_ADDR_MAX`, `pte_mkdirty()`, `pte_mkyoung()`, `update_mmu_cache()`. Dependencies: Linux page-table walkers plus SH ASID/TLB helpers from `<asm/mmu_context.h>` and `<asm/tlb.h>`. Integration role: resolves present PTEs without full page-fault handling, choosing kernel vs current `mm` lookup by address range. Risks/study notes: correctness depends on SH segment rules and `error_code` semantics; SH4 non-SMP special-case flush avoids duplicate writable TLB entries after initial write faults.

## `sources/bpf-next/arch/sh/mm/tlbflush_32.c`
Purpose: SH32 local TLB invalidation primitives. Important symbols: `local_flush_tlb_page/range/kernel_range/mm()`, `__flush_tlb_global()`, `cpu_context()`, `cpu_asid()`, `activate_context()`, `MMU_NTLB_ENTRIES/4` threshold. Dependencies: per-CPU ASID/context state, interrupt masking, low-level `local_flush_tlb_one()` and `MMUCR`. Integration role: backing implementation for generic MM/TLB APIs, switching ASIDs when flushing non-current address spaces. Risks/study notes: range flushes fall back to context invalidation instead of per-entry invalidation when large; callers must tolerate lazy reactivation of contexts.

## `sources/bpf-next/arch/sh/mm/uncached.c`
Purpose: tracks SH uncached virtual alias region. Important symbols: exported globals `uncached_start`, `uncached_end`, `cached_to_uncached`, `uncached_size`; helpers `virt_addr_uncached()`, `uncached_init()`, `uncached_resize()`. Dependencies: SH address-space constants like `P2SEG`, `memory_end`, build-time `CONFIG_29BIT`/`CONFIG_MMU`. Integration role: centralizes uncached window boundaries for code needing cache-bypassed mappings. Risks/study notes: default `cached_to_uncached = SZ_512M` is explicitly only valid in 29-bit mode until early PMB init adjusts it in 32-bit mode.

## `sources/bpf-next/arch/sh/tools/Makefile`
Purpose: generate `include/generated/machtypes.h` from SH machine-type metadata. Important symbols/config: target depends on `gen-mach-types` awk script and `mach-types` input; uses `$(AWK)` with `LC_ALL=C`. Dependencies: Kbuild `$(src)`, `$(Q)`, generated include tree. Integration role: small build rule feeding architecture-specific generated headers. Risks/study notes: output format is entirely delegated to the awk script; portability depends on consistent locale and awk behavior.

## `sources/bpf-next/arch/sparc/Kbuild`
Purpose: top-level SPARC subdirectory composition. Important symbols/config: `obj-y += kernel/ mm/ math-emu/ net/ crypto/`, conditional `vdso/` on `CONFIG_SPARC64`, `subdir- += boot` for cleaning only. Dependencies: Kbuild recursion. Integration role: establishes which SPARC subsystems always build versus conditional VDSO support. Risks/study notes: `boot` is not in `obj-y`; its products are handled separately by `arch/sparc/Makefile`.

## `sources/bpf-next/arch/sparc/Kconfig`
Purpose: main SPARC architecture configuration surface. Important symbols/config: split between `SPARC32` and `SPARC64`; many `select`s for MMU, tracing, JITs, page sizes, PCI, VDSO, compat, LEON/U-Boot options, NUMA, sparsemem, hotplug, cmdline defaults. Dependencies: generic kernel Kconfig files plus subsystem Kconfigs sourced conditionally. Integration role: defines capability matrix and feature exposure used throughout `arch/sparc/`. Risks/study notes: many features are architecture-selected rather than user-selected, so downstream code often assumes them; 32/64-bit divergence is large and critical when reading shared headers.

## `sources/bpf-next/arch/sparc/Kconfig.debug`
Purpose: SPARC-specific debug/tracing knobs. Important symbols/config: `DEBUG_DCFLUSH`, `MCOUNT`, `HAVE_HARDLOCKUP_DETECTOR_SPARC64`, `HARDLOCKUP_DETECTOR_SPARC64`. Dependencies: `SPARC64`, `DEBUG_KERNEL`, `FUNCTION_TRACER`, `HAVE_NMI`. Integration role: gates ftrace frame-pointer use and the legacy SPARC64 hardlockup detector wiring. Risks/study notes: comments note the hardlockup detector does not fully use common infrastructure interfaces.

## `sources/bpf-next/arch/sparc/Makefile`
Purpose: architecture-wide build flags and top-level SPARC image targets. Important symbols/config: selects `sparc32_defconfig` vs `sparc64_defconfig`; architecture-specific `KBUILD_CFLAGS/AFLAGS/LDFLAGS`; `BITS`, `UTS_MACHINE`; boot image targets; `vdso-install-*`; `KBUILD_IMAGE`. Dependencies: `CONFIG_SPARC32`, `CONFIG_MCOUNT`, boot submake, compiler/binutils capabilities. Integration role: encodes ABI/toolchain assumptions for both 32-bit and 64-bit kernels. Risks/study notes: flag differences are substantial (`-mcpu=v8` vs `-mcpu=ultrasparc`, register fixing, `-Wa,--undeclared-regs`); wrong toolchain support will break assembly or link semantics.

## `sources/bpf-next/arch/sparc/boot/Makefile`
Purpose: boot image packaging rules for SPARC. Important symbols/config: host tool `piggyback`, targets `image`, `zImage`, `vmlinux.aout`, `uImage`, `tftpboot.img`; `ELFTOAOUT`; `ROOT_IMG`; separate SPARC64 gzip path vs SPARC32 strip/U-Boot path. Dependencies: `strip`, `objcopy`, `gzip`, host `piggyback`, optional U-Boot load/entry/flash config values. Integration role: transforms `vmlinux` into PROM/U-Boot/tftp-consumable artifacts. Risks/study notes: SPARC32 and SPARC64 packaging diverge sharply; `ROOT_IMG` is hardcoded to `/usr/src/root.img`, so `tftpboot.img` implicitly depends on host-local filesystem state.

## `sources/bpf-next/arch/sparc/boot/install.sh`
Purpose: simple `make install` script for SPARC kernels. Important symbols/config: rotates `$4/vmlinuz` and `$4/System.map` to `.old`, writes new image and map. Dependencies: shell utilities `mv`, `cat`, `cp`; positional args from build system. Integration role: final deployment helper, minimal compared with distro-specific installers. Risks/study notes: unquoted path variables make whitespace-sensitive paths unsafe.

## `sources/bpf-next/arch/sparc/boot/piggyback.c`
Purpose: host utility that patches a SPARC a.out kernel image to embed/initrd metadata and append a compressed fs image. Important symbols: `align()`, `get_start_end()`, `get_hdrs_offset()`, `st4()`, `AOUT_TEXT_OFFSET`, `LOOKBACK`, `main()`. Dependencies: `System.map`, a.out image format, `HdrS` marker layout from early assembly, filesystem/stat APIs. Integration role: boot-time image post-processor used by `tftpboot.img` flow and SPARC PROM expectations. Risks/study notes: layout parsing is brittle by design; it assumes exact symbol names `_start/_end`, exact header marker placement, big-endian encoding, and 32-bit `unsigned int` size fields even in some 64-bit paths.

## `sources/bpf-next/arch/sparc/crypto/Kconfig`
Purpose: config menu for SPARC64 crypto opcode drivers. Important symbols/config: `CRYPTO_AES_SPARC64`, `CRYPTO_CAMELLIA_SPARC64`, both depend on `SPARC64` and select CryptoAPI pieces. Dependencies: hardware crypto instructions and matching glue/asm objects. Integration role: exposes architecture-accelerated block cipher implementations to module/kernel builds. Risks/study notes: config does not itself check CPU runtime capability; modules must self-probe before registering.

## `sources/bpf-next/arch/sparc/crypto/Makefile`
Purpose: wires SPARC crypto objects into Kbuild. Important symbols/config: `aes-sparc64-y := aes_glue.o`, `camellia-sparc64-y := camellia_asm.o camellia_glue.o`. Dependencies: matching Kconfig symbols. Integration role: builds each accelerated algorithm as a multi-object module/obj. Risks/study notes: AES is pure C glue to external assembly/helper symbols, while Camellia explicitly includes assembly in this directory.

## `sources/bpf-next/arch/sparc/crypto/aes_glue.c`
Purpose: CryptoAPI skcipher glue for SPARC64 AES opcodes. Important symbols: `struct aes_ops`, per-keysize op tables, `crypto_sparc64_aes_ctx`, `aes_set_key_skcipher()`, ECB/CBC/CTR handlers, `sparc64_has_aes_opcode()`, module init/exit. Dependencies: runtime `sparc64_elf_hwcap`, `%asr26` `CFR_AES`, external opcode helpers such as `aes_sparc64_ecb_encrypt_128`, CryptoAPI walk helpers, FPU state control via `fprs_write(0)`. Integration role: registers accelerated `ecb(aes)`, `cbc(aes)`, and `ctr(aes)` implementations with architecture-specific priority. Risks/study notes: key expansion and opcode helpers are external and trusted; correctness of partial CTR handling depends on `ctr_crypt_final()`. Clearing FPRS after use is essential to avoid leaking FPU state assumptions across kernel code.

## `sources/bpf-next/arch/sparc/crypto/camellia_asm.S`
Purpose: VIS/crypto-opcode-heavy SPARC64 Camellia implementation and key schedule. Important symbols: `camellia_sparc64_key_expand`, `camellia_sparc64_crypt`, `camellia_sparc64_load_keys`, ECB/CBC encrypt/decrypt entry points for 3- and 4-grand-round variants, `SIGMA` constants, `ROTL128` macro, `CAMELLIA_*` macro families. Dependencies: opcode/assembler macros from `<asm/opcodes.h>` and `<asm/visasm.h>`, calling conventions expected by glue C. Integration role: performance-critical backend for single-block and bulk Camellia operations. Risks/study notes: highly layout-sensitive register choreography; 128-bit keys use 3-grand-round path, longer keys use 4-grand-round path and more table material. Any ABI mismatch with glue code will be catastrophic.

## `sources/bpf-next/arch/sparc/crypto/camellia_glue.c`
Purpose: CryptoAPI registration layer around SPARC64 Camellia assembly. Important symbols: `camellia_sparc64_ctx`, `camellia_set_key()`, single-block cipher API hooks, skcipher ECB/CBC wrappers, runtime probe `sparc64_has_camellia_opcode()`, module init/exit. Dependencies: assembly entry points from `camellia_asm.S`, CryptoAPI `crypto_alg` and `skcipher_alg`, FPU state clearing. Integration role: exposes both classic cipher API (`camellia`) and block modes (`ecb(camellia)`, `cbc(camellia)`) backed by hardware opcodes. Risks/study notes: no CTR/other modes here; runtime registration is all-or-nothing, and failure unregisters partially registered algorithms.

## `sources/bpf-next/arch/sparc/crypto/crop_devid.c`
Purpose: tiny OF device-table stub for crypto opcode modules. Important symbols: `crypto_opcode_match[]`, `MODULE_DEVICE_TABLE(of, ...)`. Dependencies: OF userspace autoload scanning, module infrastructure. Integration role: ensures SPARC crypto modules can be autoloaded by matching a generic `cpu`/`sun4v` OF node. Risks/study notes: deliberately not a real functional probe table; broad match can trigger autoload whenever suitable firmware nodes exist.

## `sources/bpf-next/arch/sparc/include/asm/Kbuild`
Purpose: declares generated and generic-exported SPARC asm headers. Important symbols/config: generated syscall tables for 32/64-bit, generic reuse of `agp.h`, `kvm_para.h`, `mcs_spinlock.h`, `text-patching.h`. Dependencies: header generation pipeline. Integration role: controls installed header set under `include/generated` and `asm/`. Risks/study notes: syscall table generation is part of ABI surface.

## `sources/bpf-next/arch/sparc/include/asm/adi.h`
Purpose: top-level ADI include shim. Important symbols/config: includes `adi_64.h` only for 64-bit SPARC. Dependencies: compile-time `__sparc__` and `__arch64__`. Integration role: lets shared code include `<asm/adi.h>` without directly branching on 32/64-bit. Risks/study notes: 32-bit builds effectively get an empty header.

## `sources/bpf-next/arch/sparc/include/asm/adi_64.h`
Purpose: declarations for SPARC64 ADI capability/config state. Important symbols: `struct adi_caps`, `struct adi_config`, global `adi_state`, `mdesc_adi_init()`, inline accessors `adi_capable()`, `adi_blksize()`, `adi_nbits()`. Dependencies: later firmware discovery code populates `adi_state`. Integration role: ABI-facing source for ADI auxvec data and kernel feature tests. Risks/study notes: header exposes mutable global state contract; users must treat ADI as runtime-detected, not compile-time guaranteed.

## `sources/bpf-next/arch/sparc/include/asm/apb.h`
Purpose: register and bit definitions for the Advanced PCI Bridge. Important symbols: APB register offsets and control bits like `APB_PCI_CTL_LOW_ARB_PARK`, `APB_PCI_CTL_HIGH_ARBITER_EN`. Dependencies: none beyond consumers reading/writing bridge MMIO/config space. Integration role: hardware-description header for low-level bridge drivers. Risks/study notes: pure constants; meaning depends entirely on external driver code not shown.

## `sources/bpf-next/arch/sparc/include/asm/asm-offsets.h`
Purpose: thin include wrapper to generated offsets. Important symbols: `#include <generated/asm-offsets.h>`. Dependencies: build-generated offset header. Integration role: stable include path for assembly/C code consuming generated structure offsets. Risks/study notes: no local content; investigation must continue into generator sites if offset semantics matter.

## `sources/bpf-next/arch/sparc/include/asm/asm-prototypes.h`
Purpose: prototype collection for SPARC low-level routines. Important symbols: memory scan/zero routines, overridden `memcpy`/`memset`, 128-bit multiply helper `__multi3`, 64-bit shift helpers, dummy `VISenter()`. Dependencies: various asm headers and compiler builtins. Integration role: suppresses implicit-declaration warnings and documents low-level helper surface between C and assembly/libgcc-style code. Risks/study notes: explicit `#undef memcpy`/`memset` indicates arch-specific implementations override standard names.

## `sources/bpf-next/arch/sparc/include/asm/asm.h`
Purpose: shared assembly macros abstracting 32-bit vs 64-bit branch syntax. Important symbols: `BRANCH32`, `BRANCH_REG_ZERO`, annulled variants. Dependencies: `CONFIG_SPARC64`. Integration role: lets shared assembly source express control flow without duplicating ISA differences. Risks/study notes: 32-bit zero/nonzero macros expand to `cmp` plus branch, not single instruction, so delay-slot/layout assumptions matter.

## `sources/bpf-next/arch/sparc/include/asm/asmmacro.h`
Purpose: reusable assembly macros for trap prologues and runtime instruction patching. Important symbols: `SAVE_ALL`, `RESTORE_ALL`, `LEON_PI`, `SUN_PI_`. Dependencies: trap entry assembly and `.leon_1insn_patch` section consumers. Integration role: standardizes trap-window setup and LEON-vs-SUN patched MMU-reg instruction selection. Risks/study notes: patch macros rely on special linker/runtime patch infrastructure; ordering of `LEON_PI` before `SUN_PI_` is explicitly required.

## `sources/bpf-next/arch/sparc/include/asm/atomic.h`
Purpose: dispatcher to 32-bit or 64-bit atomic API header. Important symbols/config: includes `atomic_64.h` on 64-bit, otherwise `atomic_32.h`. Dependencies: compile target. Integration role: public entry point for SPARC atomic operations. Risks/study notes: semantics vary materially by word size and hardware support.

## `sources/bpf-next/arch/sparc/include/asm/atomic_32.h`
Purpose: 32-bit atomic API declarations/macros. Important symbols: `arch_atomic_add_return`, fetch ops, cmpxchg/xchg hooks, `arch_atomic_set/read`, generic-derived convenience macros. Dependencies: `cmpxchg.h`, barriers, generic `atomic64`. Integration role: exposes atomic_t ops for SPARC32, with implementations likely in arch library code. Risks/study notes: comments admit implementation quality limitations; SPARC32 lacks true CAS, so some atomicity is emulated and weaker than SPARC64.

## `sources/bpf-next/arch/sparc/include/asm/atomic_64.h`
Purpose: 64-bit atomic API declarations/macros. Important symbols: `ATOMIC_OPS` macro families generating prototypes for atomic and atomic64 add/sub/and/or/xor, `arch_atomic64_dec_if_positive`. Dependencies: CAS-capable `cmpxchg_64.h`, barriers. Integration role: maps Linux atomic API to SPARC64-specific out-of-line implementations. Risks/study notes: header supplies signatures only, so performance/correctness details are in assembly/C elsewhere.

## `sources/bpf-next/arch/sparc/include/asm/auxio.h`
Purpose: top-level auxiliary I/O header with common declaration. Important symbols: `auxio_register`, inclusion of `auxio_32.h` or `auxio_64.h`. Dependencies: build target and implementations elsewhere. Integration role: shared include point for LED/power/floppy-related aux registers. Risks/study notes: `auxio_register` existence is common, but detailed semantics differ strongly by 32/64-bit subheader.

## `sources/bpf-next/arch/sparc/include/asm/auxio_32.h`
Purpose: SPARC32 auxiliary I/O register definitions and helper macros. Important symbols: `AUXIO_*` bits, `set_auxio()`, `get_auxio()`, `auxio_set_lte`, `auxio_set_led`, power register bits. Dependencies: `vaddrs.h`, machine-specific implementations of auxio accessors. Integration role: supplies floppy, network link-test, LED, and power-control bit conventions for sun4m-style systems. Risks/study notes: same bit values have different meanings on some platforms (`sun4m` comments); callers must know hardware flavor.

## `sources/bpf-next/arch/sparc/include/asm/auxio_64.h`
Purpose: SPARC64 auxiliary I/O register definitions for SLAVIO and PCIO variants. Important symbols: `AUXIO_AUX1_*`, `AUXIO_AUX2_*`, `AUXIO_PCIO_*`, and function declarations `auxio_set_lte()` / `auxio_set_led()`. Dependencies: implementation code elsewhere. Integration role: documents front-panel LED, link-test, terminal-count, and power-off control registers across 64-bit platforms. Risks/study notes: multiple hardware layouts share one header; consumers need the correct bus-specific mapping.

## `sources/bpf-next/arch/sparc/include/asm/backoff.h`
Purpose: assembly macros implementing exponential backoff for contended atomic loops on SPARC64 SMP. Important symbols: `BACKOFF_SETUP`, `BACKOFF_SPIN`, `BACKOFF_LIMIT`, pause patch section `.pause_3insn_patch`. Dependencies: `CONFIG_SMP`, runtime patching for `%asr27` pause vs `%ccr` reads. Integration role: used by low-level atomic/spin algorithms to reduce strand starvation on multithreaded SPARC CPUs. Risks/study notes: macro expansion is architecture- and patch-infrastructure-sensitive; UP builds collapse to no-ops.

## `sources/bpf-next/arch/sparc/include/asm/barrier.h`
Purpose: dispatcher to 32-bit or 64-bit barrier implementation. Important symbols/config: includes `barrier_64.h` or `barrier_32.h`. Dependencies: target word size. Integration role: public arch barrier header. Risks/study notes: semantics differ: SPARC64 has custom `membar_safe()`, SPARC32 uses generic barriers.

## `sources/bpf-next/arch/sparc/include/asm/barrier_32.h`
Purpose: SPARC32 barrier header. Important symbols: simply includes `<asm-generic/barrier.h>`. Dependencies: generic implementation. Integration role: says no special SPARC32 barrier behavior is needed here. Risks/study notes: all interesting memory-ordering quirks are absent from this file.

## `sources/bpf-next/arch/sparc/include/asm/barrier_64.h`
Purpose: SPARC64 memory barrier definitions with erratum workaround. Important symbols: `membar_safe()`, `mb()`, `rmb()`, `wmb()`, acquire/release helpers, atomic-before/after macros. Dependencies: SPARC64 `membar` instruction semantics and Spitfire erratum #51. Integration role: provides the architecture’s ordering contract to generic kernel concurrency code. Risks/study notes: only `mb()` emits a real `membar`; `rmb()`/`wmb()` are compiler barriers under TSO assumptions, so portability reasoning must account for this arch-specific strength model.

## `sources/bpf-next/arch/sparc/include/asm/bbc.h`
Purpose: register map and bitfields for the UltraSPARC-III BootBus Controller. Important symbols: numerous `BBC_*` offsets and bit masks for reset, watchdog, energy-star, I2C, beep, power/reset cause. Dependencies: low-level platform management drivers. Integration role: authoritative hardware constant table for BBC access. Risks/study notes: header is dense and hardware-specific; some comments reveal semantic coupling between bits and system-level reset/power behavior.

## `sources/bpf-next/arch/sparc/include/asm/bitext.h`
Purpose: interface for a lock-protected bitmap allocator/string allocator. Important symbols: `struct bit_map`, `bit_map_string_get()`, `bit_map_clear()`, `bit_map_init()`. Dependencies: `spinlock_t`. Integration role: arch-local utility API, likely used by resource/coloring code. Risks/study notes: implementation absent here; semantics like `num_colors` and `last_*` fields suggest fragmentation-aware allocation.

## `sources/bpf-next/arch/sparc/include/asm/bitops.h`
Purpose: dispatcher to 32-bit or 64-bit bit-operations header. Important symbols/config: includes `bitops_64.h` or `bitops_32.h`. Dependencies: target architecture width. Integration role: standard include path. Risks/study notes: API surface differs between inline 32-bit wrappers and mostly declared 64-bit routines.

## `sources/bpf-next/arch/sparc/include/asm/bitops_32.h`
Purpose: SPARC32 atomic bit operation helpers. Important symbols: external `sp32___set_bit/clear_bit/change_bit`, inline `test_and_*` and plain mutators, generic includes for non-atomic and scan helpers. Dependencies: big-endian bit numbering assumption, `_LINUX_BITOPS_H` include discipline. Integration role: implements Linux bitops atop SPARC32 primitives. Risks/study notes: comments stress big-endian bit numbering; consumers debugging raw bitmaps must not assume little-endian layout intuition.

## `sources/bpf-next/arch/sparc/include/asm/bitops_64.h`
Purpose: SPARC64 bit operation API. Important symbols: declarations for `test_and_set_bit`, `set_bit`, `fls`, `ffs`, hweight helpers, generic fallback includes. Dependencies: barriers, endianness, kernel-only sections. Integration role: provides Linux bitops entry points, with implementations elsewhere. Risks/study notes: unlike 32-bit header, most core ops are out-of-line, so performance and locking guarantees live outside this snippet.

## `sources/bpf-next/arch/sparc/include/asm/btext.h`
Purpose: declaration for boot-text display discovery. Important symbols: `btext_find_display()`. Dependencies: implementation elsewhere. Integration role: tiny frontend for early text-console setup. Risks/study notes: no semantics beyond name are visible.

## `sources/bpf-next/arch/sparc/include/asm/bug.h`
Purpose: SPARC BUG/panic trap definitions. Important symbols: `BUG()`, optional verbose `do_BUG(file,line)`, `die_if_kernel()`, `HAVE_ARCH_BUG`. Dependencies: `CONFIG_BUG`, `CONFIG_DEBUG_BUGVERBOSE`, compiler trap builtin. Integration role: plugs SPARC into generic BUG framework and fatal trap handling. Risks/study notes: non-verbose mode loses file/line detail entirely; BUG ultimately becomes `__builtin_trap()`.

## `sources/bpf-next/arch/sparc/include/asm/cache.h`
Purpose: cacheline sizing/alignment constants. Important symbols: `ARCH_SLAB_MINALIGN`, `L1_CACHE_BYTES`, `SMP_CACHE_BYTES_SHIFT`, `__read_mostly`. Dependencies: `CONFIG_SPARC32`. Integration role: informs allocator alignment, per-CPU/cacheline padding, and section placement. Risks/study notes: SMP cacheline differs by word size: 32 bytes on SPARC32 vs 64 on SPARC64.

## `sources/bpf-next/arch/sparc/include/asm/cacheflush.h`
Purpose: top-level cache flush API plus `flushi()`. Important symbols: `flushi(addr)` and inclusion of `cacheflush_32.h` or `_64.h`. Dependencies: runtime/ISA-specific subheaders. Integration role: public entry point for cache/TLB maintenance interfaces. Risks/study notes: self-modifying code uses `flush` instruction directly via macro.

## `sources/bpf-next/arch/sparc/include/asm/cacheflush_32.h`
Purpose: SPARC32 cache/TLB flush API mapped onto `sparc32_cachetlb_ops`. Important symbols: macros like `flush_cache_all/mm/range/page`, `__flush_page_to_ram`, `flush_sig_insns`, DMA/page flush helpers, `flush_user_windows()`. Dependencies: `sparc32_cachetlb_ops` vtable, page/folio helpers. Integration role: abstracts per-implementation cache/TLB behavior behind runtime ops table. Risks/study notes: several operations degrade to whole-cache flushes; comments note some FIXME-style inefficiency for kmap-local paths.

## `sources/bpf-next/arch/sparc/include/asm/cacheflush_64.h`
Purpose: SPARC64 cache/window flush API. Important symbols: `flushw_all`, `flushw_user`, `flush_cache_mm`, `flush_icache_range`, dcache folio APIs, `flush_ptrace_access`, user-page copy wrappers. Dependencies: page/folio code, current `mm`, optional SMP dcache coordination. Integration role: bridges generic MM/usercopy code to SPARC64 register-window and cache coherency requirements. Risks/study notes: some flush macros are intentionally no-ops; icache flush remains needed on spitfire-class CPUs because I-cache does not snoop stores.

## `sources/bpf-next/arch/sparc/include/asm/cachetlb_32.h`
Purpose: declares SPARC32 runtime cache/TLB operations table. Important symbols: `struct sparc32_cachetlb_ops`, globals `sparc32_cachetlb_ops` and `local_ops`. Dependencies: platform-specific implementations fill function pointers. Integration role: key indirection layer used by `cacheflush_32.h` and TLB code. Risks/study notes: API mixes cache and TLB with DMA/window-related hooks, so implementers must provide a coherent whole.

## `sources/bpf-next/arch/sparc/include/asm/cachetype.h`
Purpose: helper to test whether D-cache aliases across page size. Important symbols: `cpu_dcache_is_aliasing()`, `vac_cache_size`, `L1DCACHE_SIZE`. Dependencies: `CONFIG_SPARC32`, page size constants. Integration role: lets VM/cache code choose alias-aware paths. Risks/study notes: 32-bit uses runtime variable, 64-bit compile-time macro.

## `sources/bpf-next/arch/sparc/include/asm/chafsr.h`
Purpose: exhaustive bit definitions for Cheetah/Jalapeno async fault status register. Important symbols: dozens of `CHAFSR_*`, `CHPAFSR_*`, `JPAFSR_*` flags and grouped masks like `CHAFSR_ERRORS`. Dependencies: error trap handlers and machine-check code. Integration role: hardware-decoding header for reporting and clearing CPU/system-bus ECC/protocol faults. Risks/study notes: comments are rich and effectively part of the spec; careful distinction between sticky bits, syndrome freeze/unfreeze, and AFAR ownership is critical.

## `sources/bpf-next/arch/sparc/include/asm/checksum.h`
Purpose: dispatcher to SPARC checksum implementation and feature macros. Important symbols: `_HAVE_ARCH_CSUM_AND_COPY`, `HAVE_CSUM_COPY_USER`, include of `_32` or `_64`. Dependencies: target width. Integration role: signals generic networking code that arch overrides exist. Risks/study notes: actual checksum semantics are in the subheaders.

## `sources/bpf-next/arch/sparc/include/asm/checksum_32.h`
Purpose: SPARC32 inline checksum API for IPv4/IPv6 and copy+checksum paths. Important symbols: `csum_partial`, `csum_partial_copy_nocheck`, `ip_fast_csum`, `csum_fold`, `csum_tcpudp_magic`, `csum_ipv6_magic`, `csum_add`. Dependencies: user access checks, external `__csum_partial_copy_sparc_generic`, SPARC inline asm. Integration role: performance-sensitive network stack checksumming. Risks/study notes: many routines assume alignment/even-length conventions; copy helpers return `0` on failed `access_ok`, not `-EFAULT`, so callers must follow checksum API conventions.

## `sources/bpf-next/arch/sparc/include/asm/checksum_64.h`
Purpose: SPARC64 checksum API, similar to 32-bit but more out-of-line. Important symbols: declarations for partial/copy routines, inline `csum_fold`, pseudo-header helpers, IPv6 magic, `csum_add`. Dependencies: user access, SPARC64 asm. Integration role: architecture-optimized networking checksum support. Risks/study notes: interface matches generic expectations, but implementation is split between declarations and inline folding logic.

## `sources/bpf-next/arch/sparc/include/asm/chmctrl.h`
Purpose: register/bitfield definitions for Cheetah memory controller timing and decode registers. Important symbols: `CHMCTRL_*`, `TCTRL*_*`, `MEM_DECODE_*`, `MACTRL_*`. Dependencies: memory-controller driver/EDAC code. Integration role: low-level hardware-description header. Risks/study notes: one macro appears malformed in visible text, `TCTRL4_RDWR_RD_PI_MORE_DLY 0x00000000001f000UL0`, suggesting either prompt transcription artifact or real typo worth checking in source before relying on it.

## `sources/bpf-next/arch/sparc/include/asm/clock.h`
Purpose: placeholder clock header. Important symbols: none beyond guard. Dependencies: none. Integration role: compatibility include. Risks/study notes: explicitly “Foo for now”; no functional content.

## `sources/bpf-next/arch/sparc/include/asm/clocksource.h`
Purpose: placeholder SPARC clocksource header. Important symbols: none. Dependencies: none. Integration role: reserved arch include path. Risks/study notes: no content beyond guard and copyright.

## `sources/bpf-next/arch/sparc/include/asm/cmpxchg.h`
Purpose: dispatcher to 32-bit or 64-bit compare-exchange/xchg implementation. Important symbols/config: includes `cmpxchg_64.h` or `_32.h`. Dependencies: target width. Integration role: standard entry point for atomic exchange primitives. Risks/study notes: semantics diverge strongly because SPARC32 emulates unsupported sizes.

## `sources/bpf-next/arch/sparc/include/asm/cmpxchg_32.h`
Purpose: SPARC32 xchg/cmpxchg definitions. Important symbols: `__arch_xchg`, `arch_xchg`, `__cmpxchg_u8/u16/u32/u64`, `arch_cmpxchg`, local variants. Dependencies: out-of-line emulation helpers in arch library, generic local cmpxchg fallback. Integration role: provides atomic exchange primitives despite lack of native CAS. Risks/study notes: comments confirm hashed-spinlock emulation for cmpxchg/atomics; not all sizes are equally supported natively, and invalid sizes intentionally fail at link time.

## `sources/bpf-next/arch/sparc/include/asm/cmpxchg_64.h`
Purpose: SPARC64 native CAS/CASX-based xchg and cmpxchg. Important symbols: `__cmpxchg_u32/u64/u8`, `xchg16/xchg32/xchg64`, `arch_xchg`, `arch_cmpxchg`, local variants. Dependencies: inline SPARC64 CAS instructions, generic local cmpxchg for odd sizes. Integration role: core primitive underpinning atomics, futexes, and locking. Risks/study notes: 8- and 16-bit ops are synthesized via 32-bit CAS on aligned words with big-endian bit shifts; subtle alignment/endianness reasoning is central.

## `sources/bpf-next/arch/sparc/include/asm/compat.h`
Purpose: SPARC64 32-bit-compat ABI type/layout definitions. Important symbols: `compat_stat`, `compat_stat64`, IPC structs, `is_compat_task()`, `in_compat_syscall()`, `COMPAT_UTS_MACHINE`, `COMPAT_RLIM_INFINITY`. Dependencies: `CONFIG_COMPAT`, thread flags, trap-type helper. Integration role: defines user-visible struct layouts and runtime detection used by compat syscalls. Risks/study notes: ABI layouts are fixed and sensitive; `in_compat_syscall()` hardcodes trap vector `0x110`.

## `sources/bpf-next/arch/sparc/include/asm/compat_signal.h`
Purpose: SPARC compat signal-action layout definitions. Important symbols: `struct __new_sigaction32`, `struct __old_sigaction32`. Dependencies: `CONFIG_COMPAT`, `compat_sigset_t`, native `<asm/signal.h>`. Integration role: supports translation between 32-bit userspace signal ABI and kernel internal forms. Risks/study notes: only present under compat builds.

## `sources/bpf-next/arch/sparc/include/asm/contregs.h`
Purpose: constants for control-register ASI addresses on older SPARC MMUs. Important symbols: `AC_M_*` register offsets for PCR, context pointer, fault status/address, root pointers, TLB replacement control, etc. Dependencies: MMU control code and assembly. Integration role: raw address map for alternate-space control accesses. Risks/study notes: comments encode CPU-family applicability (`s`, `h`, `v`, `t`, `r`), so consumers must know processor family.

## `sources/bpf-next/arch/sparc/include/asm/cpu_type.h`
Purpose: SPARC CPU family enumeration and model exposure. Important symbols: `enum sparc_cpu`, `sparc_cpu_model`, `SUN4M_NCPUS`. Dependencies: `CONFIG_SPARC32`. Integration role: simple platform identity API used by machine-specific init/probing. Risks/study notes: SPARC64 hardwires `sparc_cpu_model` to `sun4u` here, so finer-grained 64-bit CPU distinctions live elsewhere.

## `sources/bpf-next/arch/sparc/include/asm/cpudata.h`
Purpose: dispatcher plus shared declaration of `cpuinfo_op`. Important symbols: `cpuinfo_op`, inclusion of `cpudata_32.h` or `_64.h`. Dependencies: per-CPU definitions. Integration role: public CPUDATA header. Risks/study notes: actual fields differ substantially by sub-architecture.

## `sources/bpf-next/arch/sparc/include/asm/cpudata_32.h`
Purpose: SPARC32 per-CPU data layout. Important symbols: `cpuinfo_sparc` fields `udelay_val`, `clock_tick`, `counter`, SMP irq counters, `prom_node`, `mid`, `next`; per-CPU declaration helpers. Dependencies: percpu API. Integration role: timing and topology state for SPARC32. Risks/study notes: structure mixes hot timing fields and topology metadata without explicit cacheline separation.

## `sources/bpf-next/arch/sparc/include/asm/cpudata_64.h`
Purpose: SPARC64 per-CPU data layout. Important symbols: `cpuinfo_sparc` with `__softirq_pending`, `__nmi_count`, cache sizes/line sizes, package/core/proc IDs; per-CPU helpers. Dependencies: `trap_block.h` after non-assembler section. Integration role: core per-CPU state, including `__softirq_pending` placement relied on by trap code. Risks/study notes: comment “must be 1st” for `__softirq_pending` makes layout ABI-critical for assembly.

## `sources/bpf-next/arch/sparc/include/asm/current.h`
Purpose: current-task accessor definition. Important symbols: SPARC64 global register binding `register struct task_struct *current asm("g4")`; SPARC32 inline `__get_current()` from `current_thread_info()->task`. Dependencies: thread-info layout and SPARC64 register convention. Integration role: fast `current` access across kernel code. Risks/study notes: SPARC64 assumes `%g4` convention globally; assembly/C must preserve it.

## `sources/bpf-next/arch/sparc/include/asm/dcr.h`
Purpose: UltraSPARC-III dispatch control register bit definitions. Important symbols: `DCR_*` flags for parity, prediction, single-instruction disable, FPU IRQ ops, multiscalar dispatch. Dependencies: low-level CPU control code. Integration role: raw hardware knob definitions. Risks/study notes: no accessor logic here.

## `sources/bpf-next/arch/sparc/include/asm/dcu.h`
Purpose: UltraSPARC-III data cache unit control register definitions. Important symbols: `DCU_*` flags controlling caches, MMUs, prefetch, watchpoints. Dependencies: low-level CPU/cache setup. Integration role: raw bit constants. Risks/study notes: uses `_AC(...,UL)` for constant typing; consumers must understand side effects of toggling these bits.

## `sources/bpf-next/arch/sparc/include/asm/delay.h`
Purpose: dispatcher to 32-bit or 64-bit delay implementation. Important symbols/config: includes `delay_64.h` or `_32.h`. Dependencies: target width. Integration role: public arch delay API. Risks/study notes: behavioral split is in subheaders.

## `sources/bpf-next/arch/sparc/include/asm/delay_32.h`
Purpose: SPARC32 busy-wait delay routines. Important symbols: inline `__delay()`, out-of-line `__udelay/__ndelay`, `udelay`, `ndelay`, SMP-aware `__udelay_val`. Dependencies: `cpudata.h` or `loops_per_jiffy`. Integration role: timing primitive for drivers and low-level code. Risks/study notes: `udelay` calibration source differs between SMP and UP; accuracy depends on per-CPU `udelay_val`.

## `sources/bpf-next/arch/sparc/include/asm/delay_64.h`
Purpose: SPARC64 delay routine declarations. Important symbols: `__delay()`, `udelay()`, `mdelay()` macro. Dependencies: implementation elsewhere. Integration role: timing API. Risks/study notes: unlike 32-bit, no inline loop here; all interesting behavior is out-of-line.

## `sources/bpf-next/arch/sparc/include/asm/device.h`
Purpose: SPARC arch extensions for generic `struct device` / platform-device metadata. Important symbols: `struct dev_archdata`, `struct pdev_archdata`, `of_propagate_archdata()`. Dependencies: OpenPROM limits `PROMREG_MAX`, `PROMINTR_MAX`, OF/platform infrastructure. Integration role: stores IOMMU/STC/host-controller pointers, OF resources, IRQ arrays, NUMA node. Risks/study notes: these structs are key glue between firmware enumeration and driver probe.

## `sources/bpf-next/arch/sparc/include/asm/dma-mapping.h`
Purpose: arch DMA ops accessor. Important symbols: global `dma_ops`, `get_arch_dma_ops()`. Dependencies: `CONFIG_SPARC64`, generic DMA API. Integration role: tells generic code that SPARC64 uses global arch DMA ops while SPARC32 uses per-device ops. Risks/study notes: subtle split matters when tracing DMA behavior across 32/64-bit code.

## `sources/bpf-next/arch/sparc/include/asm/dma.h`
Purpose: SPARC DMA constants and legacy SBUS DMA register definitions. Important symbols: `DMA_CSR/ADDR/COUNT/TEST`, many `DMA_*` control/status bits, burst-size encodings, SPARC32 resource allocation hooks. Dependencies: low-level DMA/driver code. Integration role: shared hardware-definition header for SBUS/ENET/SCSI DMA controllers and generic compile compatibility. Risks/study notes: some bit names alias by device type; same numeric bit can mean different things on different DMA engines.

## `sources/bpf-next/arch/sparc/include/asm/ebus_dma.h`
Purpose: interface for EBUS DMA engine management. Important symbols: `struct ebus_dma_info`, flags, callback contract, `ebus_dma_*` APIs. Dependencies: `spinlock_t`, DMA addresses, IRQ wiring. Integration role: used by SPARC64 PCI/EBUS devices such as the floppy path shown later. Risks/study notes: callback/event model is opt-in via `EBUS_DMA_FLAG_USE_EBDMA_HANDLER`.

## `sources/bpf-next/arch/sparc/include/asm/ecc.h`
Purpose: sun4m external cache/memory-controller ECC register definitions. Important symbols: `ECC_*` register offsets and bitfields for fault control/address/status and MBus arbiter. Dependencies: MMU passthrough ASI access and ECC fault handlers. Integration role: hardware-decoding constants for older SPARC32 ECC support. Risks/study notes: comments thoroughly define status/address register layouts and should be treated as protocol documentation.

## `sources/bpf-next/arch/sparc/include/asm/eeprom.h`
Purpose: placeholder/comment-only EEPROM header. Important symbols: none. Dependencies: none. Integration role: documents shared address-space relationship with MK48T02/IDPROM. Risks/study notes: no code or constants here.

## `sources/bpf-next/arch/sparc/include/asm/elf.h`
Purpose: dispatcher to SPARC32 or SPARC64 ELF ABI header. Important symbols/config: includes `elf_64.h` or `_32.h`. Dependencies: target width. Integration role: public architecture ELF ABI surface. Risks/study notes: substantial ABI differences are pushed to subheaders.

## `sources/bpf-next/arch/sparc/include/asm/elf_32.h`
Purpose: SPARC32 ELF ABI definitions. Important symbols: relocation constants, HWCAP bits, `elf_gregset_t`, `elf_fpregset_t`, `elf_check_arch()`, `ELF_ARCH/CLASS/DATA`, `ELF_ET_DYN_BASE`, `ELF_HWCAP`. Dependencies: `ptrace.h`, `mbus.h`. Integration role: exec/core-dump/userspace ABI description for 32-bit SPARC. Risks/study notes: HWCAP exposure is fixed macro-based here, not runtime-probed from this header.

## `sources/bpf-next/arch/sparc/include/asm/elf_64.h`
Purpose: SPARC64 ELF and compat ELF ABI definitions. Important symbols: relocation constants including `R_SPARC_UA64`, extensive HWCAP/AV feature bits, 64-bit and compat regset types, `ELF_ET_DYN_BASE`, runtime `ELF_HWCAP = sparc64_elf_hwcap`, `SET_PERSONALITY()`, `ARCH_DLINFO`, `arch_setup_additional_pages()`. Dependencies: processor/ADI state, thread flags, VDSO, binfmt setup. Integration role: central ABI contract for exec, auxvec, core dumps, compat loading, VDSO, and ADI feature advertisement. Risks/study notes: this header directly injects ADI auxvec entries and toggles `TIF_32BIT`, so it is not just passive metadata.

## `sources/bpf-next/arch/sparc/include/asm/estate.h`
Purpose: UltraSPARC-III E-cache error-enable bit definitions with behavioral commentary. Important symbols: `ESTATE_ERROR_*` flags. Dependencies: error trap setup/control code. Integration role: describes which ECC/system-bus fault classes trigger which traps when enabled. Risks/study notes: comments are essential; the bits affect delivery rather than mere logging, and logged AFSR events may still occur when traps are disabled.

## `sources/bpf-next/arch/sparc/include/asm/extable.h`
Purpose: SPARC exception-table entry format. Important symbols: `struct exception_table_entry { unsigned int insn, fixup; }`. Dependencies: fixup-aware assembly/C code. Integration role: defines how faulting instruction addresses map to recovery addresses for `__ex_table`. Risks/study notes: format is minimal and arch-specific; no helper macros here.

## `sources/bpf-next/arch/sparc/include/asm/fbio.h`
Purpose: SPARC framebuffer ioctl and mmap-offset definitions, plus compat 32-bit cursor/cmap structs. Important symbols: `FBIOPUTCMAP_SPARC`, CG6/TCX/CG14 offsets, `fbcmap32`, `fbcursor32`, compat ioctl numbers. Dependencies: `uapi/asm/fbio.h`. Integration role: user/kernel ABI header for framebuffer drivers on SPARC. Risks/study notes: offsets are device-family-specific and user-visible; compat structs preserve 32-bit pointer fields as `u32`.

## `sources/bpf-next/arch/sparc/include/asm/fhc.h`
Purpose: register/bit definitions for Firehose Controller and clock board. Important symbols: `CLOCK_*`, `FHC_PREGS_*`, associated bitfields for reset, LEDs, power, JTAG, board status. Dependencies: platform management/hotplug/error code. Integration role: raw hardware-description header for high-end SPARC64 platform controllers. Risks/study notes: many bits have system reset/power implications.

## `sources/bpf-next/arch/sparc/include/asm/floppy.h`
Purpose: dispatcher to SPARC32 or SPARC64 floppy support header. Important symbols/config: includes `floppy_64.h` or `_32.h`. Dependencies: target width. Integration role: architecture hook layer for generic floppy driver. Risks/study notes: the subheaders are large and platform-specific.

## `sources/bpf-next/arch/sparc/include/asm/floppy_32.h`
Purpose: SPARC32 adaptation layer for generic floppy driver, including controller access, pseudo-DMA, PROM probing, and IRQ hookup. Important symbols: `struct sun_flpy_controller`, `sun_fdops`, `sun_floppy_init()`, `sun_82072/82077_*` port helpers, `doing_pdma`, `sun_fd_*` DMA stubs, `sparc_eject()`. Dependencies: OF/PROM APIs, auxio, IRQ, page/setup headers, generic floppy globals like `FLOPPY_IRQ`, `allowed_drive_mask`, `floppy_interrupt`. Integration role: translates generic floppy operations into sun4m-specific MMIO/pseudo-DMA behavior. Risks/study notes: pervasive global state, pseudo-DMA dependence, and direct PROM probing make this fragile; several paths `panic()` on unexpected register access.

## `sources/bpf-next/arch/sparc/include/asm/floppy_64.h`
Purpose: SPARC64 floppy adaptation for both SBUS pseudo-DMA and PCI/EBUS DMA-backed controllers. Important symbols: `sun_fdops`, pseudo-DMA globals, `sparc_floppy_irq()`, EBUS DMA state, PCI broken-drive workarounds, `sun_pci_fd_test_drive()`, `sun_floppy_init()`. Dependencies: OF/platform devices, DMA API, EBUS DMA API, auxio, NS87303 config, generic floppy globals/callbacks. Integration role: complex bridge between generic floppy core and diverse SPARC64 hardware topologies. Risks/study notes: high complexity and much mutable global state; notable hardware-specific hacks include broken connector handling and optional drive swapping. One visible bug risk: the SBUS path checks `prop` but compares uninitialized `state` instead of `prop`.

## `sources/bpf-next/arch/sparc/include/asm/fpumacro.h`
Purpose: SPARC64 FPU helper macros and state accessors. Important symbols: `struct fpustate`, `FPUSTATE`, `fprs_read()`, `fprs_write()`. Dependencies: current thread-info layout, VIS/ASI headers. Integration role: used by crypto and other kernel code that transiently uses floating-point/crypto registers. Risks/study notes: `FPUSTATE` assumes `current_thread_info()->fpregs` layout; careless use can corrupt lazy FPU management.

## `sources/bpf-next/arch/sparc/include/asm/ftrace.h`
Purpose: SPARC64 ftrace/mcount declarations. Important symbols: `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `_mcount()`, `HAVE_FUNCTION_GRAPH_FP_TEST`, `ftrace_call_adjust()`, `prepare_ftrace_return()`. Dependencies: `CONFIG_MCOUNT`, `CONFIG_DYNAMIC_FTRACE`, `CC_USE_FENTRY`. Integration role: ties SPARC64 call-site instrumentation into generic ftrace. Risks/study notes: relocation adjustment is identity here, so call-site address encoding is simple compared with some arches.

## `sources/bpf-next/arch/sparc/include/asm/futex.h`
Purpose: dispatcher to SPARC32 or SPARC64 futex helpers. Important symbols/config: includes `futex_64.h` or `_32.h`. Dependencies: target width. Integration role: public futex include path. Risks/study notes: only SPARC64 has custom atomic inline logic here.

## `sources/bpf-next/arch/sparc/include/asm/futex_32.h`
Purpose: SPARC32 futex header delegating to generic implementation. Important symbols: includes `<asm-generic/futex.h>`. Dependencies: generic futex code. Integration role: indicates no special SPARC32 futex atomics are defined here. Risks/study notes: actual futex atomicity still depends on SPARC32 cmpxchg/atomic infrastructure elsewhere.

## `sources/bpf-next/arch/sparc/include/asm/futex_64.h`
Purpose: SPARC64 futex atomic-user operations using inline `casa`. Important symbols: `__futex_cas_op` macro, `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`. Dependencies: `linux/futex.h`, `uaccess`, exception-table fixup sections, SPARC ASI semantics. Integration role: supplies generic futex core with atomic set/add/or/andn/xor and cmpxchg operations on userspace words. Risks/study notes: requires 4-byte alignment and uses fixup trampolines to convert faults into `-EFAULT`; correctness hinges on exception-table entries matching assembly labels.

## `sources/bpf-next/arch/sparc/include/asm/hardirq.h`
Purpose: dispatcher to 32-bit or 64-bit hardirq header. Important symbols/config: includes `hardirq_64.h` or `_32.h`. Dependencies: target width. Integration role: standard entry point. Risks/study notes: meaningful content only in subheaders.

## `sources/bpf-next/arch/sparc/include/asm/hardirq_32.h`
Purpose: SPARC32 hardirq header via generic code. Important symbols: includes `<asm-generic/hardirq.h>`. Dependencies: generic implementation. Integration role: no SPARC32-specific extensions. Risks/study notes: very thin wrapper.

## `sources/bpf-next/arch/sparc/include/asm/hardirq_64.h`
Purpose: SPARC64 hardirq extensions. Important symbols: `__ARCH_IRQ_STAT`, `local_softirq_pending_ref`, `ack_bad_irq()`. Dependencies: `cpudata.h` and per-CPU layout. Integration role: wires generic IRQ stat code to `__cpu_data.__softirq_pending`. Risks/study notes: depends on the cpudata field staying at the documented location.

## `sources/bpf-next/arch/sparc/include/asm/head.h`
Purpose: dispatcher to 32-bit or 64-bit early-head constants/macros. Important symbols/config: includes `head_64.h` or `_32.h`. Dependencies: target width. Integration role: shared include path for low-level boot/trap assembly. Risks/study notes: actual semantics are in subheaders.

## `sources/bpf-next/arch/sparc/include/asm/head_32.h`
Purpose: SPARC32 early boot/trap-entry macro definitions. Important symbols: `KERNBASE`, `TRAP_ENTRY`, `SRMMU_TFAULT/DFAULT`, `LINUX_SYSCALL_TRAP`, `TRAP_ENTRY_INTERRUPT`, `WINDOW_SPILL/FILL`, optional `KGDB_TRAP`. Dependencies: PSR/WIM layout, trap handlers implemented elsewhere. Integration role: trap-table assembly uses these macros to enter kernel handlers with consistent register setup. Risks/study notes: extremely control-flow-sensitive; delay slots are baked into macro sequences.

## `sources/bpf-next/arch/sparc/include/asm/head_64.h`
Purpose: SPARC64 early boot/trap constants and CPU-identification branch macros. Important symbols: `SET_GL`, `GET_GL_GLOBAL`, `KERNBASE`, `PTREGS_OFF`, `RTRAP_PSTATE*`, CPU ID constants, `BRANCH_IF_*` macros. Dependencies: `pstate.h`, privileged `rdpr` access, globals like `is_sun4v`. Integration role: used by early/trap assembly to set privileged state and select CPU-family-specific paths. Risks/study notes: branch macros inspect `%ver` and embed exact manufacturer/implementation values; mistakes here mis-route low-level errata handling.

## `sources/bpf-next/arch/sparc/include/asm/hibernate.h`
Purpose: SPARC64 hibernation saved-context layout. Important symbols: `struct saved_context` with window/FP/tick/pstate and globals `g4/g5/g6`. Dependencies: suspend/restore code elsewhere. Integration role: defines minimal CPU register state snapshot needed for hibernation. Risks/study notes: layout is ABI between C and restore assembly.

## `sources/bpf-next/arch/sparc/include/asm/highmem.h`
Purpose: SPARC32 highmem/pkmap definitions and kmap-local flush hooks. Important symbols: `highstart_pfn/highend_pfn`, `kmap_prot`, `pkmap_page_table`, `LAST_PKMAP`, `PKMAP_BASE`, `arch_kmap_local_*`, `flush_cache_kmaps()`. Dependencies: SRMMU page-table constants and cache/TLB flush APIs. Integration role: supports temporary virtual mapping of high memory pages. Risks/study notes: comments admit simplistic single-PTE-table setup and coarse whole-cache/TLB flushing.

## `sources/bpf-next/arch/sparc/include/asm/hugetlb.h`
Purpose: SPARC64 hugepage PTE API declarations and inline helpers. Important symbols: `set_huge_pte_at()`, `huge_ptep_get_and_clear()`, inline wrprotect/access-flag helpers, optional `__pud_huge_patch` entries. Dependencies: hugeTLB, page-table types, `flush_tlb_page()`. Integration role: hooks generic hugepage code into SPARC64 PTE handling and runtime patching. Risks/study notes: `huge_ptep_clear_flush()` simply returns `*ptep` here, so flush responsibility lies elsewhere or in arch semantics.

## `sources/bpf-next/arch/sparc/include/asm/hvtramp.h`
Purpose: SPARC64 hypervisor-trampoline descriptor ABI. Important symbols: `struct hvtramp_mapping`, `struct hvtramp_descr`, field-offset macros, `hv_cpu_startup()`. Dependencies: hypervisor startup assembly/code elsewhere. Integration role: defines the memory layout passed to CPU startup trampoline code. Risks/study notes: packed offset constants imply assembly consumers; structure growth must preserve contract.

## `sources/bpf-next/arch/sparc/include/asm/hw_irq.h`
Purpose: placeholder hardware IRQ include. Important symbols: none. Dependencies: none. Integration role: compatibility include path. Risks/study notes: no content.
