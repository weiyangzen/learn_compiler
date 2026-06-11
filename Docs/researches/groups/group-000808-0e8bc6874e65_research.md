## `sources/bpf-next/arch/parisc/mm/init.c`
PA-RISC MM bring-up and low-level paging setup. It defines early page tables (`swapper_pg_dir`, `pg0`, optional `pmd0`), parses `mem=` via `mem_limit_func()`, builds memblock state in `setup_bootmem()`, establishes kernel/gateway/fixmap mappings, handles init/rodata permission transitions (`set_kernel_text_rw()`, `free_initmem()`, `mark_rodata_ro()`), manages BTLB setup, and implements space-ID allocation/recycling tied to global TLB flushes.

Key dependencies are Linux memblock/resource APIs, PA-RISC PDC/BTLB/TLB helpers, and kernel section symbols such as `_text`, `__init_begin`, `_end`. Integration-wise this is the arch entrypoint for RAM discovery, resource reservation, virtual layout, strict RWX, and execmem range exposure (`execmem_arch_setup()` uses vmalloc space). Risks/study points: `map_pages()` mixes permission policy with page-table construction and relies on boot-time mapping assumptions; non-`SPARSEMEM` hole merging truncates distant ranges; SID recycling is tightly coupled to `flush_tlb_all()` semantics and differs between SMP and UP.

## `sources/bpf-next/arch/parisc/mm/ioremap.c`
PA-RISC `ioremap_prot()` wrapper with arch-specific address handling. It extends EISA ranges under `CONFIG_EISA`, rejects mappings into active normal RAM by checking `phys_addr < virt_to_phys(high_memory)` and requiring every page to be `PageReserved`, then delegates to `generic_ioremap_prot()`.

Dependencies are generic MM/IO APIs plus PA-RISC address conventions (`__va`, `virt_to_page`). Its integration role is enforcing safer device-memory remaps than the generic helper alone. Risk: the RAM exclusion logic depends on `PageReserved` classification, so any reserved-RAM edge cases are arch-policy sensitive.

## `sources/bpf-next/arch/parisc/net/Makefile`
Minimal build selection for PA-RISC BPF JIT. `bpf_jit_core.o` is always built when `CONFIG_BPF_JIT=y`, with either `bpf_jit_comp64.o` or `bpf_jit_comp32.o` chosen by `CONFIG_64BIT`.

This file is the wiring layer between Kconfig and the per-ABI JIT backends. Study note: backend split is strict, while shared logic lives in `bpf_jit_core.c`/`bpf_jit.h`.

## `sources/bpf-next/arch/parisc/net/bpf_jit.h`
Shared PA-RISC BPF JIT interface and instruction-encoding layer. It defines HPPA register numbers, `hppa_jit_context`, register-usage tracking macros, instruction encoding helpers/macros for 32-bit and 64-bit PA-RISC opcodes, branch/immediate bit helpers, code emission helpers, and cross-file prototypes such as `bpf_jit_build_prologue()`, `bpf_jit_emit_insn()`, and 64-bit division helpers.

Dependencies include kernel BPF core types and PA-RISC cache flush support. Integration role: it is the ABI-neutral contract used by both JIT backends and the core compiler driver. Risks/study points: many macros embed PA-RISC encoding details directly, so off-by-one/field-layout bugs are hard to audit; branch-range helpers (`relative_bits_ok`, `relative_branch_ok`) are central to convergence correctness.

## `sources/bpf-next/arch/parisc/net/bpf_jit_comp32.c`
32-bit PA-RISC eBPF JIT backend. It maps 64-bit BPF registers onto pairs of 32-bit HPPA regs or stack slots, builds a custom upward-growing stack frame, emits ALU/load/store/branch/call/tail-call sequences, uses millicode for 32-bit mul/div/mod and libgcc helpers for 64-bit arithmetic/shifts, and materializes prologue/epilogue logic including tail-call-counter chaining.

Dependencies are shared JIT helpers from `bpf_jit.h`, libgcc routines (`__muldi3`, `__ashldi3`, etc.), PA-RISC millicode entry points (`$$mulI`, `$$divU`, `$$remU`), and BPF verifier metadata such as `verifier_zext`. Integration-wise this is the executable translator for `CONFIG_64BIT=n`. Risks/study points: mixed register/stack register model is complex, offset adjustments for far branches are delicate, atomic BPF ops are unimplemented, and several comments indicate ABI-specific assumptions such as big-endian return-half selection.

## `sources/bpf-next/arch/parisc/net/bpf_jit_comp64.c`
64-bit PA-RISC eBPF JIT backend. It uses a simpler one-register-per-BPF-register mapping, emits native 64-bit extracts/deposits/shifts, handles 32-bit ALU ops through explicit zero/sign extension, supports kfunc-capable calls, and constructs a special prologue that embeds an ELFv1-style function descriptor area for tail-call and GP-aware execution.

Dependencies are the shared HPPA encoder layer, libgcc helpers, `struct elf64_fdesc`, and verifier metadata. Integration role: main JIT translator for `CONFIG_64BIT=y`, including tail-call, call ABI marshaling, and BPF-to-HPPA control flow lowering. Risks/study points: call emission relies on function descriptors and GP loading; branch lowering intentionally pads near branches with nops for convergence; atomic operations remain unsupported.

## `sources/bpf-next/arch/parisc/net/bpf_jit_core.c`
Common PA-RISC BPF JIT driver. It iteratively estimates instruction offsets, invokes backend body/prologue/epilogue emitters until instruction counts converge, allocates executable image memory via `bpf_jit_binary_alloc()`, finalizes RO+icache state, fills JIT line info, and exposes helper division routines used by the backends.

Dependencies are kernel BPF JIT infrastructure and the backend hooks declared in `bpf_jit.h`. Integration role: architecture entrypoint `bpf_int_jit_compile()` and policy point `bpf_jit_needs_zext()`. Risks/study points: convergence depends on stable branch sizing and prologue length; extra-pass handling for subprograms is subtle; extable sizing is reserved but no arch-specific exception emission is visible here.

## `sources/bpf-next/arch/parisc/video/Makefile`
Single-object build rule for PA-RISC STI video support. `video-sti.o` is compiled when `CONFIG_STI_CORE=y`.

Its role is purely build integration for the arch video helper. No logic beyond Kbuild gating.

## `sources/bpf-next/arch/parisc/video/video-sti.c`
Small helper exporting whether a device is the primary PA-RISC video device. `video_is_primary_device()` fetches the built-in STI ROM descriptor with `sti_get_rom(0)` and returns `true` either when no built-in graphics exists or when the queried `dev` matches `sti->dev`.

Dependencies are STI core APIs and the arch video header. Integration role: lets framebuffer drivers decide default/primary status on PA-RISC. Risk is low; behavior deliberately falls back permissively when firmware exposes no built-in STI device.

## `sources/bpf-next/arch/powerpc/Kbuild`
Top-level PowerPC arch subtree inclusion list. It pulls standard subdirs (`kernel/`, `mm/`, `lib/`, `platforms/`, etc.), conditionally adds debug/virtualization/perf/kexec subtrees, and applies fatal-warning assembler/compiler flags when `CONFIG_PPC_WERROR=y`.

This is a coarse build graph root for the architecture. Study note: `subdir- += boot tools` marks cleanup-only directories, not normal `obj-y` compilation units.

## `sources/bpf-next/arch/powerpc/Kconfig`
Primary PowerPC architecture configuration. It defines base arch capabilities (`32BIT`, `64BIT`, `MMU`, mmap randomization limits), the huge `config PPC` select matrix for generic kernel features, many PowerPC-specific toggles (ABI, relocatable/randomized kernel, page sizes, NUMA, kexec/crashdump, secure boot, bus/platform options), and includes additional platform/sysdev/KVM/livepatch Kconfig trees.

Dependencies are compiler capability probes, platform Kconfigs, and wide kernel feature menus. Integration role: this file is the central feature model driving almost every build/path decision in `arch/powerpc`. Risks/study points: the select graph is very dense, so config interactions are nontrivial; ABI/page-size/relocatable options have direct toolchain and binary-layout consequences.

## `sources/bpf-next/arch/powerpc/Kconfig.debug`
PowerPC-specific debug and test configuration menu. It defines `PPC_WERROR` override behavior, stack trace depth, hypervisor/emulation stats, code patching selftests, jump-label feature debugging, xmon options, early debug console selection, fault injection, and arch-specific debug offsets like `KASAN_SHADOW_OFFSET`.

Dependencies are generic debug subsystems plus PowerPC platform capabilities. Integration role: centralizes arch debug instrumentation and early-boot console choices. Study note: several early-debug choices explicitly warn they can make a kernel unbootable on mismatched hardware.

## `sources/bpf-next/arch/powerpc/Makefile`
Main PowerPC build rules and toolchain flag orchestration. It auto-detects cross prefixes, selects default defconfigs, sets ABI/endianness/BITS flags, configures module linker behavior, applies numerous compiler feature flags (`-mabi`, `-mcmodel`, `-mprefixed`, `-mpcrel`, no altivec/vsx/mma/spe, no unwind tables), defines boot image targets, generated defconfigs, `vdso_prepare`, stack protector setup, and a binutils 2.37 guard.

Dependencies are Kconfig symbols, toolchain feature tests, and many subordinate boot/vdso scripts. Integration role: this is the architecture’s central build policy file, directly shaping emitted PPC code and supported targets. Risks/study points: many flags are ABI-sensitive; module/percpu relocation comments explain why `-mcmodel=large` is forced in some cases; generated boot-image targets are extensive and firmware-specific.

## `sources/bpf-next/arch/powerpc/boot/44x.h`
Small board helper header for 44x boot wrappers. It declares `ebony_init()` and `bamboo_init()`.

Integration role is just exposing board-specific init hooks to other boot-wrapper code. No local logic.

## `sources/bpf-next/arch/powerpc/boot/4xx.c`
Shared 4xx/44x boot-wrapper hardware fixup library. It computes RAM size from SDRAM/Denali/MQ controller registers, applies 440-family errata, resets via DBCR, quiesces Ethernet/MAL, populates EBC ranges into the FDT, and computes several families of CPU/PLB/OPB/EBC/UART clocks from DCR/SDR/CPR PLL state.

Dependencies are boot-wrapper device tree helpers, DCR/SDR register macros, PVR reads, and board-specific hardware layout assumptions. Integration role: reused by 4xx platform wrappers to convert firmware state into corrected FDT memory/clock/device metadata before booting the kernel. Risks/study points: multiple code paths are tightly coupled to exact register encodings and board-model quirks; several routines `fatal()` on inconsistent controller values.

## `sources/bpf-next/arch/powerpc/boot/4xx.h`
Public prototypes for the shared 4xx boot helper library. It exposes memory-size fixups, reset, Ethernet quiesce, EBC range fixup, and clock-fixup functions for different IBM 4xx variants.

Integration role is straightforward API surfacing for board wrappers like `bamboo.c`. No implementation logic.

## `sources/bpf-next/arch/powerpc/boot/Makefile`
PowerPC boot-wrapper build system. It selects `BOOTCC`/`BOOTAR`, chooses 32-bit vs 64-bit wrapper ABI, applies boot-wrapper-safe compile flags, stages copied zlib/libfdt sources into the build dir, builds `wrapper.a` plus platform-specific objects, defines many wrapped image targets (`zImage`, `dtbImage`, `uImage`, `cuImage`, `treeImage`, `simpleImage`), and installs wrapper tooling/assets.

Dependencies span libfdt, zlib inflate sources, arch board wrappers, host tools (`addnote`, `hack-coff`, `mktree`), and the shell `wrapper` script. Integration role: it is the packaging layer turning `vmlinux` plus dtbs/initrds into firmware-specific bootable images. Risks/study points: copied-source staging is intentionally nontrivial; image target matrix is large and board-config driven; wrapper compilation forces no FPU/vector/pcrel/prefixed instructions.

## `sources/bpf-next/arch/powerpc/boot/addnote.c`
Host-side ELF post-processor used by the boot-wrapper flow. It opens an ELF image, detects 32/64-bit and endianness manually, finds spare space after existing program headers, adds two `PT_NOTE` program headers plus CHRP and IBM RPA note payloads, and rewrites `e_phnum`.

Dependencies are only libc/syscalls; no libelf is used. Integration role: make Open Firmware on RS/6000-class systems treat the image correctly by providing note program headers rather than sections. Risks/study points: it relies on fixed-size scratch buffer and preexisting zeroed slack space, so it is deliberately brittle outside expected boot image layouts.

## `sources/bpf-next/arch/powerpc/boot/bamboo.c`
Board-specific boot-wrapper init for Bamboo. `bamboo_fixups()` applies 440EP clock fixups, SDRAM sizing, EMAC quiesce, and MAC address injection for `ethernet0/1`; `bamboo_init()` installs those fixups, sets reset hook to `ibm44x_dbcr_reset`, initializes the FDT, and starts the serial console.

Dependencies are shared 4xx/44x helpers and boot-wrapper platform ops. Integration role: board entrypoint used by the 44x wrapper image for Bamboo. Risk is primarily board hardcoding: fixed clock values and MMIO addresses must match the platform.

## `sources/bpf-next/arch/powerpc/boot/cpm-serial.c`
Boot-wrapper serial console backend for Freescale CPM SMC/SCC UARTs. It models CPM registers/BDs, issues CPM1/CPM2 commands, initializes buffer descriptors in MURAM, rehomes parameter RAM for CPM2 SMC when needed, and exposes `open/putc/getc/tstc` callbacks through `serial_console_data`.

Dependencies are boot-wrapper I/O primitives, FDT helpers (`dt_get_virtual_reg`, `finddevice`, `get_parent`), and CPM register layout/device-tree conventions. Integration role: early console transport for boards whose firmware already configured CPM serial hardware. Risks/study points: it assumes a compatible DT layout and available MURAM chunking; descriptor placement and direct register pokes are highly hardware-specific.

## `sources/bpf-next/arch/powerpc/boot/crt0.S`
Boot-wrapper startup assembly for PPC32 and PPC64. It establishes the entry descriptor, computes runtime-vs-link addresses, applies self-relocations for PIE-style images by scanning the dynamic section, flushes icache over text, clears BSS, optionally switches to a platform stack, calls `platform_init`, and jumps into `start`; the PPC64 half also provides a `prom` trampoline that preserves register/MSR state across firmware calls.

Dependencies are linker-defined symbols (`__dynamic_start`, `__rela_dyn_start`, `_start`, `_etext`, `__bss_start`, `_end`) and PPC ABI conventions. Integration role: first executable code in the boot wrapper, enabling self-relocation and a usable runtime before C code runs. Risks/study points: relocation parsing is handwritten for both ELF32 and ELF64; firmware-return/endian/MSR handling on PPC64 is delicate and ABI-critical.

## `sources/bpf-next/arch/powerpc/boot/crtsavres.S`
32-bit-only compiler support stubs for saving/restoring GPRs, derived from GCC runtime assembly. It provides `_savegpr_*`, `_restgpr_*`, and `_restgpr_*_x` entry points used by compiler-generated prologues/epilogues under certain PPC32 ABIs.

Dependencies are PPC32 calling convention expectations; PPC64 explicitly errors out because the linker supplies equivalent helpers there. Integration role: boot-wrapper runtime support to satisfy compiler-generated calls without dragging in external libgcc pieces. Study note: the code is linear fallthrough sequences, so symbol placement is semantically important.

## `sources/bpf-next/arch/powerpc/boot/cuboot-52xx.c`
Old U-Boot compatibility wrapper for MPC5200-class boards. It captures bootloader `bd_t`, fixes up memory, MACs, CPU/bus clocks, and updates the SoC node’s `bus-frequency`/`system-frequency` using an IMMR register-derived divider, then installs those fixups after FDT and serial init.

Dependencies are `cuboot.h`, legacy `ppcboot.h` data layout, and device-tree helper APIs. Integration role: board-family bridge from legacy U-Boot parameter passing into modern FDT-based kernel boot expectations. Risk: SoC-node lookup falls back across several compatible strings because DTS naming is inconsistent.

## `sources/bpf-next/arch/powerpc/boot/cuboot-824x.c`
Legacy U-Boot wrapper for 824x boards. It imports `bd_t`, fixes memory/MAC/CPU clocks, stamps `bus-frequency` on the SoC node, and propagates that clock into child serial nodes under the same parent.

Dependencies are the generic cuboot compatibility layer and boot-wrapper DT helpers. Integration role is similar to other `cuboot-*` files: normalize bootloader-provided runtime data into FDT properties. Risk is low but the serial-node update assumes the device tree uses `devtype = "serial"` and a standard parent relationship.

## `sources/bpf-next/arch/powerpc/boot/cuboot-83xx.c`
Legacy U-Boot compatibility wrapper for 83xx boards. It applies memory fixups, writes two Ethernet MACs by alias, sets CPU clocks, updates SoC `bus-frequency`, and propagates that frequency to serial children.

Dependencies mirror the other cuboot wrappers. Integration role: 83xx-specific DT normalization at boot-wrapper time. Study note: MAC handling uses aliases rather than bulk MAC fixup, so DT alias correctness matters.

## `sources/bpf-next/arch/powerpc/boot/cuboot-85xx-cpm2.c`
Legacy U-Boot compatibility wrapper for 85xx boards with CPM2. It fixes memory, three Ethernet MAC aliases, CPU/bus clocks, SoC/serial `clock-frequency`, and additionally programs the CPM2 BRG node’s clock from `bd.bi_brgfreq`.

Dependencies are `TARGET_85xx`/`TARGET_CPM2` bootloader structs and the generic DT helper layer. Integration role: boot-time adaptation for a board family that needs both standard SoC clocks and CPM-specific BRG clock publication. Risk: clock propagation depends on locating compatible nodes exactly as expected in the DT.
