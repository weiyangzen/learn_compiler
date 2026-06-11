## `sources/bpf-next/Makefile`
- Purpose: top-level Linux kernel/Kbuild entrypoint for version `7.1.0-rc2`; orchestrates in-tree, out-of-tree, and external module builds, config flows, tool bootstrap, packaging, cleaning, docs, Rust, DT, selftests, and final `vmlinux`/module linkage.
- Important symbols/config: `KBUILD_OUTPUT`/`O=`, `KBUILD_EXTMOD`/`M=`, `ARCH`, `CROSS_COMPILE`, `LLVM`, `KBUILD_VERBOSE`, `KBUILD_CHECKSRC`, `KBUILD_CLIPPY`, `KBUILD_MODULES`, `KBUILD_BUILTIN`, `LDFLAGS_vmlinux`, `KBUILD_*FLAGS`, `RUSTC_BOOTSTRAP`, `CLIPPY_CONF_DIR`, `KERNELRELEASE`, `KBUILD_IMAGE`, `INSTALL_*`.
- Dependencies: includes `scripts/Kbuild.include`, `scripts/subarch.include`, `scripts/Makefile.compiler`, optional `scripts/Makefile.clang`, `arch/$(SRCARCH)/Makefile`, and many feature-specific script makefiles; shells out to toolchain binaries, `scripts/*`, `tools/*`, `Documentation/*`, `rust/*`.
- Integration role: central policy layer connecting Kconfig outputs (`include/config/auto.conf*`) to actual compile/link flags and to architecture makefiles; also exports the environment consumed by sub-makes and external module builds.
- Risks: behavior is heavily target-sensitive (`mixed-build`, single-target, out-of-tree, external-module paths); flag ordering matters, especially after `scripts/Makefile.gcc-plugins`; many correctness/security features are injected here (`CFI`, `LTO`, stack init, stack protector, shadow call stack, RELR).
- Study notes: read this as phased control flow: early recursion/output-dir normalization, config-target split, toolchain setup, arch include, config sync, feature-flag assembly, then concrete targets (`prepare`, `vmlinux`, `modules`, `clean`).

## `sources/bpf-next/arch/Kconfig`
- Purpose: shared architecture capability and policy Kconfig layer, included after `arch/$(SRCARCH)/Kconfig`, defining generic arch feature switches, security/toolchain knobs, MMU/page-size options, ABI quirks, and kernel-wide arch contracts.
- Important symbols/config: scheduler topology (`SCHED_SMT`, `SCHED_CLUSTER`, `SCHED_MC`), probing/instrumentation (`KPROBES`, `UPROBES`, `JUMP_LABEL`, `STATIC_CALL_*`), security/toolchain (`STACKPROTECTOR*`, `SHADOW_CALL_STACK`, `LTO*`, `CFI*`, `RELR`, `STRICT_*_RWX`), VM/MMU (`MMU_GATHER_*`, `ARCH_MMAP_RND_BITS*`, `PAGE_SIZE_*`, `VMAP_STACK`), ABI quirks (`CLONE_BACKWARDS*`, `OLD_SIG*`, `COMPAT_32BIT_TIME`).
- Dependencies: many symbols are pure arch capability contracts selected by per-arch Kconfig; includes `kernel/gcov/Kconfig` and `scripts/gcc-plugins/Kconfig`.
- Integration role: this file is the bridge between per-arch declarations and generic code paths. It exposes what generic kernel subsystems may assume from an architecture and what optional compiler/linker features are legal.
- Risks: some options explicitly affect ABI or binary layout (`CFI_ICALL_NORMALIZE_INTEGERS`, page size, function alignment, compat syscall quirks); many `depends on $(cc-option...)`/tool version checks mean buildability and runtime semantics depend on exact toolchain.
- Study notes: separate “capability symbols” (`HAVE_*`, `ARCH_SUPPORTS_*`, `ARCH_HAS_*`) from user-facing policy symbols (`SECCOMP`, `VMAP_STACK`, `LTO_*`, `CFI`); the former are mostly selected by arch code.

## `sources/bpf-next/arch/alpha/Kbuild`
- Purpose: minimal Alpha subdirectory build manifest.
- Important symbols/config: `obj-y += kernel/ mm/`, `obj-$(CONFIG_MATHEMU) += math-emu/`, `subdir- += boot`.
- Dependencies: controlled by `CONFIG_MATHEMU`; boot is listed for cleaning/recursion support.
- Integration role: tells generic Kbuild which Alpha subtrees participate in the build and which are conditional.
- Risks: very small file, but omitting a subtree here would silently drop objects from the arch build.
- Study notes: use it together with `arch/alpha/Makefile`; `Kbuild` declares subdirs, while `Makefile` carries arch-specific flags and top-level arch targets.

## `sources/bpf-next/arch/alpha/Kconfig`
- Purpose: Alpha architecture selection and platform-specific configuration matrix.
- Important symbols/config: root `ALPHA` selects many generic capabilities and constraints; machine choice (`ALPHA_GENERIC`, `ALPHA_DP264`, `ALPHA_MARVEL`, etc.); firmware/runtime knobs (`ALPHA_SRM`, `ALPHA_QEMU`, `ALPHA_WTINT`); SMP/CPU count; timer frequency (`HZ_*`); memory setup (`ARCH_SPARSEMEM_ENABLE`); `SRM_ENV`.
- Dependencies: heavily uses `select` to assert Alpha’s generic kernel contracts such as `MODULES_USE_ELF_RELA`, `HAVE_ARCH_SECCOMP_FILTER`, `MMU_GATHER_NO_RANGE`, `ZONE_DMA`, `HAVE_PAGE_SIZE_8KB`.
- Integration role: maps Alpha hardware families and firmware assumptions onto generic arch/Kconfig features and later build flags in `arch/alpha/Makefile`.
- Risks: some booleans encode hardware/firmware compatibility assumptions that materially affect bootability (`ALPHA_SRM`, `ALPHA_QEMU`, `ALPHA_WTINT`, system-type choice); `NR_CPUS` bounds and machine choice alter SMP reachability.
- Study notes: the file is split between “what Alpha supports globally” and “which Alpha platform variant is being targeted”; the latter controls CPU/chipset feature symbols like `ALPHA_EV6`, `ALPHA_TSUNAMI`, `ALPHA_CIA`.

## `sources/bpf-next/arch/alpha/Kconfig.debug`
- Purpose: Alpha debug/boot-compat Kconfig extras.
- Important symbols/config: `EARLY_PRINTK`, duplicated `ALPHA_LEGACY_START_ADDRESS` definitions with complementary dependencies/defaults, `MATHEMU`.
- Dependencies: `EARLY_PRINTK` depends on `ALPHA_GENERIC || ALPHA_SRM`; `MATHEMU` depends on `DEBUG_KERNEL && !SMP` for prompt visibility and otherwise defaults on.
- Integration role: controls early visibility and bootloader compatibility behavior, plus whether software FP completion lives in kernel or as module.
- Risks: the duplicated `ALPHA_LEGACY_START_ADDRESS` is intentional but easy to misread; it changes where the kernel expects to start, directly affecting legacy bootloader compatibility versus newer console requirements.
- Study notes: this file is more about boot/debug survivability than runtime features.

## `sources/bpf-next/arch/alpha/Makefile`
- Purpose: Alpha arch makefile defining arch-specific compiler/linker flags, boot image targets, and header-generation hook.
- Important symbols/config: `NM := $(NM) -B`, `LDFLAGS_vmlinux := -static -N`, `CHECKFLAGS += -D__alpha__`, `cflags-y` with `-mno-fp-regs`, `-ffixed-8`, `-Wa,-mev6`, CPU-tuned `-mcpu`/`-mtune` per `CONFIG_ALPHA_*`, `libs-y += arch/alpha/lib/`.
- Dependencies: driven by `CONFIG_ALPHA_EV56`, `CONFIG_ALPHA_EV6`, `CONFIG_ALPHA_EV67`, `CONFIG_ALPHA_GENERIC`, `CONFIG_ALPHA_POLARIS`, `CONFIG_ALPHA_SX164`.
- Integration role: injects Alpha ISA/assembler constraints into the global build and defines default `all boot` as `arch/alpha/boot/vmlinux.gz`; also delegates syscall header generation via `archheaders`.
- Risks: CPU/assembler flags are ABI/codegen critical; `-mno-fp-regs` and fixed register usage imply boot/runtime code assumptions. The arch makefile also exports `LIBS_Y` for boot linker scripts.
- Study notes: pair this with `arch/alpha/boot/Makefile`; this file defines the arch-wide compile model, while boot-specific image assembly happens below.

## `sources/bpf-next/arch/alpha/boot/Makefile`
- Purpose: builds Alpha bootloader artifacts and post-processes kernel/boot stubs into SRM/BOOTP-compatible images.
- Important symbols/config: `hostprogs := tools/mkbb tools/objstrip`, outputs `vmlinux.gz`, `bootimage`, `bootpfile`, `bootpzfile`, generated size headers `ksize.h`/`kzsize.h`, `OBJSTRIP`, `LDFLAGS_boot*`, `OBJ_bootlx/bootph/bootpzh`.
- Dependencies: consumes top-level `vmlinux`, `LIBS_Y`, `STRIP`, `gzip`, host helper tools, and optional `INITRD`.
- Integration role: assembles small bootloader executables, strips them to raw payloads, concatenates them with kernel payloads, and produces media-/protocol-specific boot images.
- Risks: uses shell `ls -l | awk '{print $5}'` for image sizes, which is simple but brittle; boot headers and image concatenation rely on exact binary sizes/layouts. `INITRD` is a build-time append, not a generic install mechanism.
- Study notes: image flow is `vmlinux` -> stripped/raw -> size headers -> bootloader-linked stubs -> concatenated final artifacts.

## `sources/bpf-next/arch/alpha/boot/bootp.c`
- Purpose: BOOTP loader for an uncompressed Alpha kernel image.
- Important symbols/config: `find_pa`, `pal_init`, `move_stack`, `switch_to_osf_pal`, `runkernel`, `KERNEL_ORIGIN`, `START_ADDR`, `ZERO_PGE`, `INITRD_IMAGE_SIZE`.
- Dependencies: Alpha firmware/runtime interfaces from `<asm/console.h>`, `<asm/hwrpb.h>`, `<asm/io.h>` and generated `ksize.h`; depends on assembly helpers in `head.S`.
- Integration role: validates HWRPB assumptions, switches PALcode, relocates initrd/kernel to safe physical addresses, writes boot args and initrd metadata into `ZERO_PGE`, then jumps to kernel entry.
- Risks: highly layout-sensitive magic addresses (`VPTB`, `L1`, `START_ADDR`, `4*KERNEL_SIZE`, `5*KERNEL_SIZE`); comments admit console/virtual/physical overlap quirks. After “no callbacks or printouts from here on out”, diagnostics disappear.
- Study notes: this is a firmware-stage relocation shim, not the normal kernel decompressor; compare with `main.c` and `bootpz.c` for the three boot paths.

## `sources/bpf-next/arch/alpha/boot/bootpz.c`
- Purpose: BOOTP loader for a compressed Alpha kernel image, including optional initrd relocation and decompression.
- Important symbols/config: `check_range`, `find_pa`, `pal_init`, `decompress_kernel`, `SP_on_entry`, virtual and kernel address-range macros, `MALLOC_AREA_SIZE`, `K_COPY_IMAGE_*`, `REAL_INITRD_SIZE`.
- Dependencies: same firmware/PAL helpers as `bootp.c`, plus `decompress_kernel` from `misc.c` and generated `kzsize.h`.
- Integration role: detects virtual-to-physical overlap between loaded boot image and target kernel placement, chooses in-place vs temporary decompression, moves stack if necessary, copies initrd, populates `ZERO_PGE`, and jumps to the kernel.
- Risks: overlap handling is delicate and address-translation dependent; `MALLOC_AREA_SIZE` and several comments are explicitly marked FIXME. Dummy `__kmalloc` exists only to satisfy linked inflate code, which is a notable boot-stage hack.
- Study notes: this file is the most complex Alpha boot path because it must reason about compressed payload location, decompression workspace, and firmware-loaded image aliasing.

## `sources/bpf-next/arch/alpha/boot/head.S`
- Purpose: Alpha boot assembly entry and low-level PAL/stack helpers.
- Important symbols/config: `__start`, `wrent`, `wrkgp`, `switch_to_osf_pal`, `tbi`, `halt`, `move_stack`.
- Dependencies: includes `<asm/pal.h>` and calls C entry `start_kernel`; `switch_to_osf_pal` is used by the C bootloaders.
- Integration role: provides the real reset/entry trampoline, register preservation around PAL switch, TLB invalidation helpers, and stack relocation used before copying kernel/initrd.
- Risks: register and stack discipline is exacting; `move_stack` copies the current stack page-by-page without higher-level safety checks. PAL interactions are architecture/firmware specific and non-portable.
- Study notes: `switch_to_osf_pal` is the key ABI boundary between the C bootloader and PAL firmware expectations.

## `sources/bpf-next/arch/alpha/boot/main.c`
- Purpose: simple Alpha bootloader path that reads `vmlinux` directly from firmware boot device rather than from a prebuilt BOOTP payload.
- Important symbols/config: `openboot`, `close`, `load`, `pal_init`, `runkernel`, `KERNEL_SIZE`, `START_ADDR`, `ZERO_PGE`.
- Dependencies: SRM callback APIs from `<asm/console.h>` and HWRPB/PAL helpers; generated `ksize.h`.
- Integration role: firmware-facing loader that opens boot device, reads kernel image into `START_ADDR`, copies kernel args into `ZERO_PGE`, and transfers control.
- Risks: `load()` explicitly does not implement non-empty `ENV_BOOTED_FILE`; the busy-wait after `runkernel()` is dead-path fallback. Less defensive relocation logic than `bootp.c`/`bootpz.c`.
- Study notes: this is the “direct device read” boot path; it is simpler because it does not handle compressed payload relocation logic.

## `sources/bpf-next/arch/alpha/boot/misc.c`
- Purpose: boot-stage gzip decompression support adapted from old gzip/inflate code.
- Important symbols/config: boot-local I/O hooks (`puts` -> `srm_printk`), `fill_inbuf`, `flush_window`, `error`, `decompress_kernel`, `WSIZE`, `HEAP_SIZE`, `free_mem_ptr`, `free_mem_end_ptr`.
- Dependencies: textually includes `../../../lib/inflate.c`; uses boot allocator expectations from that code and boot-stage `malloc`, plus SRM console output.
- Integration role: provides the decompression engine used by `bootpz.c` to inflate the compressed kernel before final relocation.
- Risks: hard-coded temporary memory sizing (`0x200000`) is called out as FIXME; allocator/input/output globals make this single-shot and stateful. Any unexpected decompressor memory need can corrupt adjacent boot data.
- Study notes: because `inflate.c` is included directly, symbol names and expected helper functions in this file are part of the decompressor ABI.

## `sources/bpf-next/arch/alpha/boot/stdio.c`
- Purpose: tiny bootloader-local libc subset for string length and formatted printing support.
- Important symbols/config: `strnlen`, local `do_div`, `skip_atoi`, `number`, `vsprintf`, `sprintf`, formatting flags (`ZEROPAD`, `SIGN`, etc.).
- Dependencies: only `<linux/string.h>` and `<linux/stdarg.h>`; intended for boot code where full libc/kernel printf machinery is unavailable.
- Integration role: supports boot-time console output paths such as `srm_printk`.
- Risks: intentionally minimal formatting coverage; not a drop-in full `vsprintf`. Pointer and integer width handling is tuned for this environment, not generic userspace/kernel APIs.
- Study notes: useful as a self-contained example of freestanding formatting code for early boot.

## `sources/bpf-next/arch/alpha/boot/tools/mkbb.c`
- Purpose: host utility to install/merge an SRM bootblock onto a device.
- Important symbols/config: local `disklabel` definition, `bootblock` union overlay, checksum over 63 quadwords, arguments `device lxboot`.
- Dependencies: host libc/syscalls only; deliberately avoids kernel header dependency on `asm/disklabel.h`.
- Integration role: post-processing/install tool used by the boot makefile for `bootimage`, preserving the on-disk disklabel while replacing bootblock code and recomputing checksum.
- Risks: writes directly to the target device; error handling exits with status `0` in many failure cases, which is questionable for scripting. Structure layout must exactly match disk/firmware expectations.
- Study notes: the union is the key: one view exposes disklabel placement, another exposes checksum position.

## `sources/bpf-next/arch/alpha/boot/tools/objstrip.c`
- Purpose: host utility to extract raw bootable payloads from ELF or ECOFF executables and optionally create primary SRM bootblocks.
- Important symbols/config: modes `-v`, `-b`, `-p`; ELF path via `elfhdr`/`elf_phdr`; ECOFF/a.out path via `struct exec`; `BLOCK_SIZE=512`.
- Dependencies: host headers plus Linux object-format headers (`linux/a.out.h`, `linux/coff.h`, `linux/elf.h`); build assumes Alpha target objects.
- Integration role: converts linked boot stubs and kernel images into flat binaries consumed by `arch/alpha/boot/Makefile` for final image concatenation.
- Risks: assumes OMAGIC/one-program-header style layout and warns “forgot to link with -N?”; format parsing is strict and binary-layout dependent. In `-p` mode it emits a bootblock describing size in sectors.
- Study notes: this is an ABI-critical tool for Alpha boot image construction; linker flags in the boot makefile are chosen to satisfy its assumptions.

## `sources/bpf-next/arch/alpha/include/asm/Kbuild`
- Purpose: Alpha exported/generated asm-header build manifest.
- Important symbols/config: `generated-y += syscall_table.h`; `generic-y += agp.h asm-offsets.h kvm_para.h mcs_spinlock.h text-patching.h`.
- Dependencies: Kbuild header generation/symlink machinery.
- Integration role: tells header installation/generation which asm headers are Alpha-specific generated outputs versus generic asm-generic fallbacks.
- Risks: wrong generic/generated classification would break includes or installed UAPI/kernel header shape.
- Study notes: short but important for include-tree composition.

## `sources/bpf-next/arch/alpha/include/asm/agp_backend.h`
- Purpose: Alpha-private AGP backend interface definitions.
- Important symbols/config: `alpha_agp_mode` bitfield union, `alpha_agp_info`, `alpha_agp_ops`.
- Dependencies: forward references to `struct pci_controller`, `dma_addr_t`, `struct agp_memory`.
- Integration role: declares the architecture-side contract between Alpha chipset support and generic/driver AGP code.
- Risks: `alpha_agp_mode` bitfield layout is ABI-sensitive and compiler/endianness dependent; consumers must share the same interpretation of capability/mode bits.
- Study notes: the file is interface-only; actual behavior lives in platform backend implementations not shown here.

## `sources/bpf-next/arch/alpha/include/asm/asm-prototypes.h`
- Purpose: central Alpha asm/C prototype aggregation for exported low-level helpers.
- Important symbols/config: includes checksum/console/page/string/uaccess headers and declares division/remainder helpers like `__divl`, `__divq`, `__udiv_qrnnd`.
- Dependencies: `asm-generic/asm-prototypes.h` plus Alpha headers.
- Integration role: provides prototypes needed by module versioning and generic code that references arch assembly routines.
- Risks: missing or mismatched prototypes here can produce incorrect modversion signatures or implicit-declaration mismatches for assembly helpers.
- Study notes: because Alpha selects `HAVE_ASM_MODVERSIONS`, prototype visibility matters beyond compile hygiene.

## `sources/bpf-next/arch/alpha/include/asm/atomic.h`
- Purpose: Alpha implementation of atomic and atomic64 operations using LL/SC-style instructions.
- Important symbols/config: macro generators `ATOMIC_OP*`, exported relaxed-return/fetch ops, `arch_atomic_fetch_add_unless`, `arch_atomic64_fetch_add_unless`, `arch_atomic64_dec_if_positive`, unconditional `smp_mb()` placement policy.
- Dependencies: `<asm/barrier.h>`, `<asm/cmpxchg.h>`, Alpha `ldl_l/stl_c` and `ldq_l/stq_c` instruction semantics.
- Integration role: supplies the arch backend for Linux atomic APIs, including ordering behavior used by locks, refcounts, and many generic subsystems.
- Risks: this file explicitly documents that Alpha needs extra fences even for “relaxed”/“release” composition due to dependency-ordering weakness; memory-model subtleties are the main study target.
- Study notes: the retry loops branch via `.subsection 2` for predictor friendliness; compare fence behavior here with more ordinary arches.

## `sources/bpf-next/arch/alpha/include/asm/barrier.h`
- Purpose: Alpha memory-barrier primitives and acquire-load override.
- Important symbols/config: `mb`, `rmb`, `wmb`, `__smp_load_acquire`, `__ASM_SMP_MB`.
- Dependencies: includes `asm-generic/barrier.h`; uses Alpha’s strong need for explicit `mb`.
- Integration role: foundational ordering layer used by atomics, bitops, cmpxchg, and generic barrier macros.
- Risks: `rmb()` being defined as full `mb()` reflects Alpha’s weak ordering; performance/correctness tradeoffs elsewhere depend on this.
- Study notes: `__smp_load_acquire` here relies on `READ_ONCE` rather than an extra instruction sequence, which is notable in combination with Alpha’s generic barrier layering.

## `sources/bpf-next/arch/alpha/include/asm/bitops.h`
- Purpose: Alpha atomic/non-atomic bit operation implementations and bit-scan helpers.
- Important symbols/config: atomic setters/testers with LL/SC loops, `clear_bit_unlock`, `xor_unlock_is_negative_byte`, `ffz`, `__ffs`, `fls64`, optional EV67 fast paths via `__kernel_cttz/ctlz/ctpop`, `sched_find_first_bit`.
- Dependencies: `<asm/barrier.h>`, Alpha instruction helpers like `__kernel_cmpbge`, `__kernel_extbl`; generic bitops fallbacks/includes.
- Integration role: backend for Linux bitmap/lock-bit operations and scheduler fast-path search helpers.
- Risks: many operations are 32-bit word based (`int *m = ... + (nr >> 5)`), so caller expectations about bit numbering/layout matter. Ordering differs between plain and lock/unlock variants.
- Study notes: this is a good Alpha-specific example of balancing ancient ISA quirks, SMP barriers, and optional CPU-generation intrinsics.

## `sources/bpf-next/arch/alpha/include/asm/bug.h`
- Purpose: Alpha `BUG()` implementation using PAL bugcheck.
- Important symbols/config: `BUG()` emits `call_pal PAL_bugchk` followed by encoded line/file metadata; `HAVE_ARCH_BUG`.
- Dependencies: `<asm/pal.h>`, generic bug infrastructure.
- Integration role: architecture-specific fatal assertion path used by generic kernel BUG handling.
- Risks: embeds `__FILE__` and `__LINE__` directly in the instruction stream/data, which is toolchain/layout sensitive; comment notes `.gprel32` is unsafe for modules.
- Study notes: compact file, but it shows how Alpha surfaces debug metadata to firmware-level trap machinery.

## `sources/bpf-next/arch/alpha/include/asm/cache.h`
- Purpose: Alpha cache-line geometry definitions.
- Important symbols/config: `L1_CACHE_BYTES`/`SHIFT` are `64/6` for `CONFIG_ALPHA_GENERIC || CONFIG_ALPHA_EV6`, else `32/5`; `SMP_CACHE_BYTES = L1_CACHE_BYTES`.
- Dependencies: selected CPU configuration.
- Integration role: feeds generic alignment/cacheline-sensitive kernel code and slab/percpu layout.
- Risks: cacheline size is ABI-adjacent for structure alignment/padding decisions; generic build vs specific CPU selection changes this.
- Study notes: tiny header, but it reflects the per-CPU-generation tuning chosen earlier in Alpha Kconfig/Makefile.

## `sources/bpf-next/arch/alpha/include/asm/cacheflush.h`
- Purpose: Alpha instruction-cache flush semantics for kernel/module and userspace contexts.
- Important symbols/config: `flush_icache_range`, SMP vs UP behavior (`imb` vs `smp_imb`), `flush_icache_user_page`, `flush_icache_pages`, `__load_new_mm_context`.
- Dependencies: `<linux/mm.h>`, `<linux/sched.h>` on UP, generic cacheflush header.
- Integration role: provides arch hooks used after module text updates, ptrace breakpoint writes, and executable page modifications.
- Risks: comments explicitly warn the kernel-range flush is overkill for userspace; userspace flushing relies on ASN/mm-context semantics rather than line-by-line invalidation.
- Study notes: understanding Alpha’s ASN-tagged icache is key to reading why userspace icache flushing is implemented via context reload.

## `sources/bpf-next/arch/alpha/include/asm/checksum.h`
- Purpose: declarations and one inline helper for Alpha checksum routines.
- Important symbols/config: `ip_fast_csum`, `csum_tcpudp_magic`, `csum_partial`, `csum_and_copy_from_user`, `csum_partial_copy_nocheck`, `ip_compute_csum`, inline `csum_fold`, `csum_ipv6_magic`.
- Dependencies: `<linux/in6.h>` and `__user` copy paths.
- Integration role: interface between generic networking code and Alpha-optimized checksum/copy routines.
- Risks: API contracts mention alignment/even-length expectations; misuse can silently produce wrong checksums.
- Study notes: implementation is elsewhere, but this header documents the key performance-sensitive networking hooks Alpha provides.

## `sources/bpf-next/arch/alpha/include/asm/cmpxchg.h`
- Purpose: Alpha exchange and compare-exchange primitives for 8/16/32/64-bit objects.
- Important symbols/config: `____xchg_u{8,16,32,64}`, `____cmpxchg_u{8,16,32,64}`, dispatchers `____xchg`/`____cmpxchg`, `arch_xchg`, `arch_cmpxchg`, local variants, bad-pointer linker traps.
- Dependencies: Alpha LL/SC instructions and barrier semantics; used by atomics and locking code.
- Integration role: core RMW primitive layer for lock-free updates and generic cmpxchg-based helpers.
- Risks: sub-word operations rewrite full 64-bit aligned words via insert/extract/mask sequences, so alignment and aliasing assumptions matter. Fully ordered variants sandwich operations with `smp_mb()`.
- Study notes: compare local vs ordered forms carefully; the architecture exposes both because Alpha’s memory ordering needs are stronger than on many CPUs.

## `sources/bpf-next/arch/alpha/include/asm/compiler.h`
- Purpose: Alpha compiler header shim.
- Important symbols/config: just includes `<uapi/asm/compiler.h>`.
- Dependencies: UAPI header tree.
- Integration role: keeps arch include structure consistent even when no extra in-kernel overrides are needed.
- Risks: none visible here beyond include-path correctness.
- Study notes: a placeholder-style header; useful mostly to confirm no Alpha-private compiler macro overrides are present in this subset.

## `sources/bpf-next/arch/alpha/include/asm/console.h`
- Purpose: declarations for Alpha SRM/console callback interface.
- Important symbols/config: callback APIs (`callback_puts/getc/open/read/getenv/setenv/save_env`), `srm_fixup`, `srm_puts`, `srm_printk`, `callback_init_done`, `callback_init`.
- Dependencies: includes `<uapi/asm/console.h>` and forward-declares HWRPB/CRB structures.
- Integration role: primary firmware ABI surface consumed by bootloaders and likely early platform code.
- Risks: callback signatures are firmware ABI, so buffer sizes, units, and calling conventions must remain exact.
- Study notes: this header is the key link between Alpha boot C code and SRM firmware services.

## `sources/bpf-next/arch/alpha/include/asm/core_cia.h`
- Purpose: Alpha CIA/PYXIS/ALCOR chipset register map plus I/O accessors for sparse/dense PCI spaces.
- Important symbols/config: extensive CSR/memory-space defines, error/status bitfields, `el_CIA_sysdata_mcheck`, inline accessors `cia_ioread*`/`cia_iowrite*`, `cia_*map`, BWX variants, inclusion of `asm/io_trivial.h`.
- Dependencies: chipset-specific address map constants like `IDENT_ADDR`, Alpha byte-manipulation helpers (`__kernel_extbl`, `__kernel_inswl`, etc.), optional `CONFIG_ALPHA_PYXIS`.
- Integration role: hardware abstraction for a major family of Alpha core-logic chipsets, providing MMIO/PIO translation and machine-check data structures.
- Risks: sparse-space accesses are highly nontrivial and encode transfer width into address bits; mistakes here corrupt device I/O semantics. Choice between dense/sparse/BWX paths is platform critical.
- Study notes: this is one of the most ABI/hardware-dense headers in the subset; understand the address-encoding comment before reading the inline accessors.

## `sources/bpf-next/arch/alpha/include/asm/core_irongate.h`
- Purpose: Alpha IRONGATE (AMD-751/761) chipset register map and I/O access model.
- Important symbols/config: `Irongate0`/`Irongate1` CSR structs, memory-space bases (`IRONGATE_MEM/IO/CONF`), `IGCSR()` config-space addressing, machine-check frame `el_IRONGATE_sysdata_mcheck`, inline `irongate_*` mapping helpers.
- Dependencies: Alpha address constants and `asm/io_trivial.h`; optional `USE_48_BIT_KSEG`.
- Integration role: provides platform definitions and MMIO/PIO mapping semantics for Nautilus/Irongate-based Alpha systems, parallel to `core_cia.h` for a different chipset family.
- Risks: CSR struct layout is hardware ABI; config-space addressing macro encodes bus/device/function/register directly into physical address space. `irongate_is_mmio()` boundary logic is address-range sensitive.
- Study notes: unlike CIA’s sparse-space complexity, Irongate uses linear accesses; comparing these two headers shows how much chipset choice shapes Alpha’s low-level I/O model.
