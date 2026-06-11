## `sources/bpf-next/arch/arm/Kconfig`
- Purpose: top-level ARM architecture Kconfig. It establishes default capabilities, CPU/platform menus, boot/ABI knobs, memory layout, errata workarounds, and feature exposure for the rest of `arch/arm`.
- Important symbols/config: `config ARM` is the anchor and bulk-selects many generic kernel capabilities; notable high-impact knobs are `ARM_HAS_GROUP_RELOCS`, `ARM_PATCH_PHYS_VIRT`, `PHYS_OFFSET`, `ARCH_MULTIPLATFORM`, `PAGE_OFFSET`, `ARM_PAN`, `SMP`, `THUMB2_KERNEL`, `AEABI`/`OABI_COMPAT`, `XIP_KERNEL`, `AUTO_ZRELADDR`, `USE_OF`, `ATAGS`, `EFI`, and many `ARM_ERRATA_*`.
- Dependencies/integration: pulls in platform Kconfigs, `arch/arm/mm/Kconfig`, `arch/arm/common/Kconfig`, power/cpufreq/cpuidle Kconfigs, and gates build/link behavior later used by `arch/arm/Makefile` and the compressed boot path.
- Risks/study notes: `select`-heavy architecture Kconfig makes dependency flow non-local; several boot options are mutually constraining (`XIP_KERNEL`, `ARM_APPENDED_DTB`, `AUTO_ZRELADDR`, `ARM_PATCH_PHYS_VIRT`, `ARCH_MULTIPLATFORM`); errata toggles are platform- and security-relevant, and many only work on non-multiplatform kernels.

## `sources/bpf-next/arch/arm/Kconfig.debug`
- Purpose: ARM-specific debug and unwinder configuration, especially early low-level UART output and page-table/W+X inspection.
- Important symbols/config: `ARM_PTDUMP_DEBUGFS`, `ARM_DEBUG_WX`, unwinder choice (`UNWINDER_FRAME_POINTER` vs `UNWINDER_ARM`), `DEBUG_LL`, `DEBUG_UNCOMPRESS`, `EARLY_PRINTK`, `PID_IN_CONTEXTIDR`, and the large matrix of platform-specific `DEBUG_*UART*` options plus `DEBUG_UART_PHYS`/`DEBUG_UART_VIRT`.
- Dependencies/integration: `CONFIG_DEBUG_LL_INCLUDE` later selects the assembly backend consumed by `boot/compressed/debug.S` and `misc.c`; `DEBUG_UNCOMPRESS` adds decompressor debug code in `boot/compressed/Makefile`.
- Risks/study notes: the low-level debug choice is highly board-specific and wrong UART selections can silently brick early boot visibility; this file also contains a lot of address metadata that is effectively ABI-like for early boot/debug paths.

## `sources/bpf-next/arch/arm/Makefile`
- Purpose: ARM architecture build policy for the main kernel image: ABI flags, ISA/tuning flags, endianness, machine directory selection, boot image targets, and per-task stack protector preparation.
- Important symbols/config: `LDFLAGS_vmlinux`, `CFLAGS_ABI`, `CFLAGS_ISA`, `TEXT_OFFSET`, `machine-*` maps, `KBUILD_IMAGE`, and `stack_protector_prepare` logic extracting `TSK_STACK_CANARY` from generated offsets.
- Dependencies/integration: consumes Kconfig state such as `AEABI`, `THUMB2_KERNEL`, `MMU`, `CPU_*`, `XIP_KERNEL`, `STACKPROTECTOR_PER_TASK`; drives sub-builds in `arch/arm/boot`, `arch/arm/tools`, platform directories, and optionally `arch/arm/vdso`.
- Risks/study notes: build correctness depends on tightly-coupled compiler/linker flags and CPU selection; `TEXT_OFFSET` and machine directory mappings are boot-critical; the per-task stack protector path depends on generated offsets and compiler/plugin support.

## `sources/bpf-next/arch/arm/boot/Makefile`
- Purpose: boot artifact orchestration for ARM, turning `vmlinux` into `Image`, `zImage`, `xipImage`, `uImage`, and `bootpImage`.
- Important symbols/config: `ZRELADDR` derived from `CONFIG_PHYS_OFFSET + TEXT_OFFSET`, `UIMAGE_LOADADDR`, XIP-vs-non-XIP target logic, and the `check_for_multiple_loadaddr` guard for `uImage`.
- Dependencies/integration: feeds `boot/compressed`, `boot/bootp`, and `boot/dts`; exports `ZRELADDR`/`PHYS_OFFSET` to sub-makes; consumes `CONFIG_XIP_KERNEL` and `CONFIG_ZBOOT_ROM`.
- Risks/study notes: multiple possible load addresses break `uImage`; `ZRELADDR` is only computed when `CONFIG_PHYS_OFFSET` is set, so build-time vs runtime address derivation matters.

## `sources/bpf-next/arch/arm/boot/bootp/Makefile`
- Purpose: builds `bootpImage`, a combined zImage+initrd wrapper with fixed physical addresses.
- Important symbols/config: derives `PARAMS_PHYS` and `INITRD_PHYS` from `PHYS_OFFSET`, uses `initrd_offset-*` defaults for a few legacy platforms, and passes `initrd_phys`/`params_phys` linker symbols into `bootp.lds`.
- Dependencies/integration: packages `arch/arm/boot/zImage` via `kernel.o` and the user-supplied `INITRD` via `initrd.o`; uses `init.S` as the stub that relocates the initrd and appends ATAGs.
- Risks/study notes: address assumptions are strict (`PARAMS_PHYS` within 4 MB of `ZRELADDR`, initrd in RAM); build fails unless `PHYS_OFFSET`/`PARAMS_PHYS`, `INITRD_PHYS`/`INITRD_OFFSET`, and `INITRD` are provided coherently.

## `sources/bpf-next/arch/arm/boot/bootp/init.S`
- Purpose: early assembly stub prepended to `bootpImage`; relocates the embedded initrd and appends an `ATAG_INITRD2` entry before jumping into the embedded kernel.
- Important symbols/config: `_start`, `move`, and the `data` object carrying `initrd_start`, `initrd_phys`, `initrd_size`, ATAG constants, and `params_phys`.
- Dependencies/integration: relies on linker-provided symbols from `bootp/Makefile`; transfers control to `kernel_start` from `kernel.S`; expects an ATAG list or synthesizes `ATAG_CORE`.
- Risks/study notes: the copy loop assumes 32-byte chunking and no overlap problems beyond its simple forward move; this path is ATAG-only and predates DT-first boot flows.

## `sources/bpf-next/arch/arm/boot/bootp/initrd.S`
- Purpose: wraps the external initrd file into the image as raw binary data.
- Important symbols/config: `initrd_start` and `initrd_end`, with `.incbin INITRD`.
- Dependencies/integration: `INITRD` is injected by `AFLAGS_initrd.o`; `init.S` uses these symbols to locate and move the payload.
- Risks/study notes: no validation here; correctness depends entirely on the build-time `INITRD` path and size/address handling elsewhere.

## `sources/bpf-next/arch/arm/boot/bootp/kernel.S`
- Purpose: wraps `arch/arm/boot/zImage` as an in-image binary blob.
- Important symbols/config: `kernel_start`, `kernel_end`, and `.incbin "arch/arm/boot/zImage"`.
- Dependencies/integration: paired with `init.S`; the branch to `kernel_start` transfers into the normal zImage entry path after initrd tagging.
- Risks/study notes: it hardcodes the zImage path; this is packaging glue, not a relocator or validator.

## `sources/bpf-next/arch/arm/boot/compressed/Makefile`
- Purpose: builds the relocatable decompressor/zImage payload and selects compression, debug, DT, EFI, and CPU-specific helper objects.
- Important symbols/config: `HEAD`, `OBJS`, `ZTEXTADDR`/`ZBSSADDR`, `MALLOC_SIZE`, `compress-*`, `libfdt_objs`, `KBSS_SZ`, `LDFLAGS_vmlinux`, and the `check_for_bad_syms` / `check_for_multiple_zreladdr` guards.
- Dependencies/integration: consumes `../Image`, links `head.S`, `misc.c`, string helpers, optional `atags_to_fdt.c`, `fdt_check_mem_start.c`, EFI stub library, and many assembly fragments.
- Risks/study notes: PIC constraints are strict; private `.bss` symbols are rejected because they create relocations the decompressor cannot fix independently; compression backend and DT/EFI features materially change the boot binary layout.

## `sources/bpf-next/arch/arm/boot/compressed/ashldi3.S`
- Purpose: exposes `__aeabi_llsl` for the decompressor by reusing the generic ARM implementation.
- Important symbols/config: just `#include "../../lib/ashldi3.S"`.
- Dependencies/integration: linked when 64-bit shift helpers are needed in the compressed binary.
- Risks/study notes: thin wrapper; semantics live in the shared ARM lib source, not here.

## `sources/bpf-next/arch/arm/boot/compressed/atags_to_fdt.c`
- Purpose: translates legacy ARM ATAG boot data into a mutable FDT in the decompressor.
- Important symbols/config: `atags_to_fdt()`, helper setters/getters (`setprop*`, `getprop`, `get_cell_size`), `merge_fdt_bootargs()`, `hex_str()`, and `NR_BANKS`.
- Dependencies/integration: uses `libfdt`, `asm/setup.h`, and `misc.h`; called from `head.S` when `CONFIG_ARM_APPENDED_DTB` and optionally `CONFIG_ARM_ATAG_DTB_COMPAT` are enabled.
- Risks/study notes: only a subset of ATAGs is handled (`CMDLINE`, `MEM`, `INITRD2`, `SERIAL`); memory bank accumulation is bounded by `NR_BANKS`; bootarg merge behavior differs based on `CONFIG_ARM_ATAG_DTB_COMPAT_CMDLINE_EXTEND`.

## `sources/bpf-next/arch/arm/boot/compressed/big-endian.S`
- Purpose: flips the CPU into big-endian mode early in the decompressor for BE32 CPUs with CP15.
- Important symbols/config: direct CP15 `c1` control register manipulation setting bit 7.
- Dependencies/integration: included conditionally from the compressed build when `CONFIG_CPU_ENDIAN_BE32` and `CONFIG_CPU_CP15` are set.
- Risks/study notes: minimal but extremely sensitive; an endian-mode mismatch here would break the rest of early boot immediately.

## `sources/bpf-next/arch/arm/boot/compressed/bswapsdi2.S`
- Purpose: exposes `__bswapsi2`/`__bswapdi2` for the decompressor via shared ARM library code.
- Important symbols/config: just `#include "../../lib/bswapsdi2.S"`.
- Dependencies/integration: linked when byte-swap helpers are required by compressed boot code.
- Risks/study notes: wrapper only.

## `sources/bpf-next/arch/arm/boot/compressed/debug.S`
- Purpose: provides `putc` for decompressor debug output, either through platform low-level UART macros or semihosting.
- Important symbols/config: `ENTRY(putc)`, `CONFIG_DEBUG_LL_INCLUDE`, `CONFIG_DEBUG_UART_FLOW_CONTROL`, and semihosting path with `semi_writec_buf`.
- Dependencies/integration: selected by `CONFIG_DEBUG_UNCOMPRESS`; depends on the Kconfig-selected debug backend include and is used by `misc.c`/`head.S` debug flows.
- Risks/study notes: semihosting requires a debugger/emulator that traps the special SVC/BKPT; wrong low-level UART backend means silent early boot.

## `sources/bpf-next/arch/arm/boot/compressed/decompress.c`
- Purpose: thin decompression frontend selecting the kernel compression backend and exporting `do_decompress()`.
- Important symbols/config: conditional inclusion of `decompress_inflate.c`, `decompress_unlzo.c`, `decompress_unlzma.c`, `decompress_unxz.c`, `decompress_unlz4.c`; `do_decompress()` delegates to `__decompress`.
- Dependencies/integration: used by `misc.c`; local string helpers are declared manually because this is a freestanding decompressor environment.
- Risks/study notes: XZ path explicitly undefines/restores `memcpy`/`memmove` to avoid KASAN wrapper interference; only one compression backend should be active in practice.

## `sources/bpf-next/arch/arm/boot/compressed/efi-header.S`
- Purpose: emits an ARM PE/COFF/EFI header into the compressed image so the kernel can be launched as an EFI application.
- Important symbols/config: `__initial_nops`, `__EFI_HEADER`, DOS `MZ` signature trick, PE/COFF headers, section table, `__efi_start`, and calculated sizes like `__pecoff_code_size`.
- Dependencies/integration: consumed from `head.S`; enabled by `CONFIG_EFI_STUB`; relies on linker symbols later defined in `vmlinux.lds.S`.
- Risks/study notes: this is binary-format-sensitive code, not ordinary boot logic; layout, alignment, and header fields are tightly coupled with linker script output.

## `sources/bpf-next/arch/arm/boot/compressed/fdt.c`
- Purpose: reuses generic libfdt core logic inside the decompressor.
- Important symbols/config: `#include "../../../../lib/fdt.c"`.
- Dependencies/integration: paired with `fdt_ro.c`, `fdt_rw.c`, and `fdt_wip.c` when FDT mutation or validation is needed during boot.
- Risks/study notes: wrapper only; behavior is inherited from shared libfdt code.

## `sources/bpf-next/arch/arm/boot/compressed/fdt_check_mem_start.c`
- Purpose: validates or overrides the traditional `AUTO_ZRELADDR`-derived RAM base using FDT memory descriptions.
- Important symbols/config: `fdt_check_mem_start()`, `get_prop()`, `get_cells()`, `get_val()`, and use of `/chosen/linux,usable-memory-range`, `linux,usable-memory`, and `reg`.
- Dependencies/integration: called from `head.S` before finalizing `r4` when `CONFIG_AUTO_ZRELADDR` and `CONFIG_USE_OF` are enabled.
- Risks/study notes: only handles up to two address/size cells; if the DT memory map disagrees with PC-masking, it rounds the chosen base up to 2 MiB to preserve phys/virt patching assumptions.

## `sources/bpf-next/arch/arm/boot/compressed/fdt_ro.c`
- Purpose: imports read-only libfdt helpers for the decompressor.
- Important symbols/config: `#include "../../../../lib/fdt_ro.c"`.
- Dependencies/integration: supports DT inspection in `fdt_check_mem_start.c` and `atags_to_fdt.c`.
- Risks/study notes: wrapper only.

## `sources/bpf-next/arch/arm/boot/compressed/fdt_rw.c`
- Purpose: imports read-write libfdt helpers for the decompressor.
- Important symbols/config: `#include "../../../../lib/fdt_rw.c"`.
- Dependencies/integration: needed for `fdt_open_into()` and property/node mutation in `atags_to_fdt.c`.
- Risks/study notes: wrapper only.

## `sources/bpf-next/arch/arm/boot/compressed/fdt_wip.c`
- Purpose: imports libfdt work-in-progress helpers for the decompressor.
- Important symbols/config: `#include "../../../../lib/fdt_wip.c"`.
- Dependencies/integration: part of the minimal libfdt bundle linked into the compressed image.
- Risks/study notes: wrapper only.

## `sources/bpf-next/arch/arm/boot/compressed/font.c`
- Purpose: embeds the Acorn 8x8 font used by old Acorn decompressor text output paths.
- Important symbols/config: `#include "../../../../lib/fonts/font_acorn_8x8.c"`.
- Dependencies/integration: only linked when `CONFIG_ARCH_ACORN` pulls in `font.o` and `ll_char_wr.o`.
- Risks/study notes: data wrapper only; relevant to legacy framebuffer-ish decompressor output.

## `sources/bpf-next/arch/arm/boot/compressed/head-sa1100.S`
- Purpose: SA1100-specific prelude merged into the decompressor head for cache/MMU shutdown and optional machine ID forcing.
- Important symbols/config: `__SA1100_start`, optional `CONFIG_SA1100_COLLIE` machine ID override, cache line walk/flush, and control register clearing.
- Dependencies/integration: linked into `head.S` by the compressed `Makefile` when `CONFIG_ARCH_SA1100=y`.
- Risks/study notes: assumes bootloader may leave caches/MMU active; correctness depends on running these operations before decompression overwrites memory.

## `sources/bpf-next/arch/arm/boot/compressed/head-sharpsl.S`
- Purpose: Sharp Zaurus-specific machine autodetection because the bootloader does not pass a machine ID.
- Important symbols/config: `__SharpSL_start`, board ID constants, `get_flash_ids`, and direct probing of TC6393, PXA CPU ID, W100, SCOOP2, and NAND flash ID.
- Dependencies/integration: included when `CONFIG_PXA_SHARPSL_DETECT_MACH_ID` is enabled; it sets `r7` to a `MACH_TYPE_*` value before normal boot continues.
- Risks/study notes: this is hardware-probe boot logic using fixed MMIO addresses, so it is brittle by design and very board-family specific.

## `sources/bpf-next/arch/arm/boot/compressed/head-xscale.S`
- Purpose: XScale-specific decompressor prelude for flushing caches and disabling MMU/caches before further boot.
- Important symbols/config: `__XScale_start`, 64 KB cache walk, write-buffer drain, and control register bit clearing.
- Dependencies/integration: linked when `CONFIG_CPU_XSCALE=y`.
- Risks/study notes: like the SA1100 hook, it protects decompression from stale cache state left by firmware.

## `sources/bpf-next/arch/arm/boot/compressed/head.S`
- Purpose: the core ARM zImage entry/decompressor assembly. It handles state transitions, debug, optional HYP/EFI paths, auto RAM-base detection, appended DTB handling, self-relocation, GOT/BSS fixups, cache/MMU control, decompression, and final kernel handoff.
- Important symbols/config: `start`, `cache_on/off/clean_flush`, `call_cache_fn`, `proc_types`, `wont_overwrite`, `__enter_kernel`, `efi_enter_kernel`, appended-DTB and ATAG-to-FDT logic, plus many CPU-specific cache helpers.
- Dependencies/integration: pulls in `efi-header.S`, optional `hyp-stub.S`, calls `fdt_check_mem_start()`, `atags_to_fdt()`, `decompress_kernel()`, and depends on linker-script symbols from `vmlinux.lds.S`.
- Risks/study notes: this is the most boot-critical file in the subset. The LSB-in-`r4` convention for deferred cache setup, PIC relocation/GOT fixup rules, DTB growth/placement, and per-CPU cache method table are key study points.

## `sources/bpf-next/arch/arm/boot/compressed/hyp-stub.S`
- Purpose: reuses the shared ARM hypervisor-mode stub implementation inside the decompressor build.
- Important symbols/config: `#include "../../kernel/hyp-stub.S"`.
- Dependencies/integration: enabled when `CONFIG_ARM_VIRT_EXT=y`; used by `head.S` for HYP-mode boot/return paths.
- Risks/study notes: wrapper only, but it feeds a sensitive privilege-mode transition path.

## `sources/bpf-next/arch/arm/boot/compressed/lib1funcs.S`
- Purpose: exposes ARM libgcc-like helpers such as `__aeabi_uidivmod` inside the compressed image.
- Important symbols/config: `#include "../../lib/lib1funcs.S"`.
- Dependencies/integration: linked because the decompressor is freestanding and cannot rely on the full kernel/libgcc environment.
- Risks/study notes: wrapper only.

## `sources/bpf-next/arch/arm/boot/compressed/ll_char_wr.S`
- Purpose: legacy low-level character rendering routine for decompressor output on Acorn-style systems.
- Important symbols/config: `ll_write_char`, lookup table anchors in `LC0`, and `con_charconvtable`; contains separate 1bpp, 4bpp, and 8bpp write loops.
- Dependencies/integration: compiled for `CONFIG_ARCH_ACORN`; consumes font data from `font.c` and platform variables such as `bytes_per_char_h` and `video_size_row`.
- Risks/study notes: highly platform-specific handwritten rendering code; it assumes external globals and fixed display formats.

## `sources/bpf-next/arch/arm/boot/compressed/misc-ep93xx.h`
- Purpose: EP93xx decompressor-time hardware workarounds, mainly disabling TS72xx watchdogs and resetting Ethernet MAC DMA before decompression.
- Important symbols/config: `ep93xx_ethernet_reset()`, `ts72xx_watchdog_disable()`, `ep93xx_decomp_setup()`, raw MMIO helpers, and board predicates like `machine_is_ts72xx()`.
- Dependencies/integration: included by `misc.c` only when `CONFIG_ARCH_EP93XX=y`.
- Risks/study notes: direct fixed-address MMIO and board filtering make this a fragile but practical firmware-cleanup shim; duplicate machine checks are visible (`edb9302a`, `edb9307a`, `edb9315a` each repeated).

## `sources/bpf-next/arch/arm/boot/compressed/misc.c`
- Purpose: decompressor runtime support: console output, fatal error handling, global decompression state, optional EP93xx setup, and the `decompress_kernel()` entry point called from assembly.
- Important symbols/config: `__machine_arch_type`, `putstr()`, `error()`, `__div0()`, `decompress_kernel()`, `__fortify_panic()`, and optional `icedcc_putc()` variants.
- Dependencies/integration: includes `CONFIG_UNCOMPRESS_INCLUDE`, calls `do_decompress()` from `decompress.c`, and is entered from `head.S`.
- Risks/study notes: intentionally freestanding and minimal; `error()` hard-halts; boot output path is selected indirectly by debug Kconfig.

## `sources/bpf-next/arch/arm/boot/compressed/misc.h`
- Purpose: header for decompressor-local interfaces and shared globals.
- Important symbols/config: prototypes for `error()`, `decompress_kernel()`, `atags_to_fdt()`, `fdt_check_mem_start()`, `do_decompress()`, plus externs for `free_mem_ptr`, `free_mem_end_ptr`, `input_data`, `input_data_end`.
- Dependencies/integration: shared by `misc.c`, `decompress.c`, DT helpers, and other decompressor C code.
- Risks/study notes: small but central; defines the contract between assembly boot code and C decompressor helpers.

## `sources/bpf-next/arch/arm/boot/compressed/piggy.S`
- Purpose: embeds the compressed kernel payload produced as `piggy_data` into the decompressor image.
- Important symbols/config: `input_data`, `input_data_end`, and `.incbin "arch/arm/boot/compressed/piggy_data"`.
- Dependencies/integration: `misc.c`/`decompress.c` use these symbols as the compressed input buffer.
- Risks/study notes: pure binary packaging glue.

## `sources/bpf-next/arch/arm/boot/compressed/string.c`
- Purpose: small standalone string/memory library for the decompressor.
- Important symbols/config: local `memcpy`, `memmove`, `strlen`, `strnlen`, `memcmp`, `strcmp`, `memchr`, `strchr`, `strrchr`, `memset`; KASAN alias workaround for `__memcpy`/`__memmove`/`__memset`.
- Dependencies/integration: linked instead of the main kernel string library because the decompressor is freestanding and built without normal runtime support.
- Risks/study notes: intentionally simple byte loops favor portability over performance; KASAN alias handling is important to avoid link failures when global configs enable sanitizer redirection.

## `sources/bpf-next/arch/arm/boot/compressed/vmlinux.lds.S`
- Purpose: linker script for the compressed ARM kernel image, defining boot headers, code/data placement, GOT handling, appended piggy data, EFI data section, BSS/stack, and magic constants.
- Important symbols/config: `_start`, `_table_start`, `__piggy_size_addr`, `_got_start/_got_end`, `_edata`, `_edata_real`, `_magic_*`, `__bss_start`, `_end`, `__pecoff_*`.
- Dependencies/integration: tightly coupled with `head.S`, `efi-header.S`, and `boot/compressed/Makefile`; emits the header table consumed by bootloaders and decompressor code.
- Risks/study notes: it discards `.data` to enforce PIC-safe decompressor rules, except EFI stub data; the final `ASSERT(_edata_real == _edata)` guards against unexpected extra sections changing on-disk layout.

## `sources/bpf-next/arch/arm/boot/deflate_xip_data.sh`
- Purpose: post-processes `xipImage` to replace the trailing `.data` section with a gzip-compressed version for `CONFIG_XIP_DEFLATED_DATA`.
- Important symbols/config: `sym_val()` reads `__data_loc`, `_edata_loc`, `_xiprom` from `vmlinux`; `dd` copies the prefix and `KGZIP -9` compresses the tail.
- Dependencies/integration: called from `boot/Makefile` via the XIP image rule; relies on `scripts/file-size.sh`, `NM`, `KGZIP`, and the assumption that `.data` extends to file end.
- Risks/study notes: strong layout assumptions are enforced explicitly; if `_edata_loc` does not match the file end, the script aborts instead of producing a malformed XIP image.

## `sources/bpf-next/arch/arm/boot/dts/Makefile`
- Purpose: top-level ARM DT subtree dispatcher.
- Important symbols/config: `subdir-y += ...` enumerates vendor/family directories under `arch/arm/boot/dts`.
- Dependencies/integration: Kbuild descends into these subdirectories to collect `dtb-*` targets and overlay flags.
- Risks/study notes: simple index only; coverage and board exposure are defined in child Makefiles.

## `sources/bpf-next/arch/arm/boot/dts/actions/Makefile`
- Purpose: declares Actions Semi Owl DTBs.
- Important symbols/config: `dtb-$(CONFIG_ARCH_ACTIONS)` with five `owl-s500-*` boards.
- Dependencies/integration: builds only when `CONFIG_ARCH_ACTIONS=y`.
- Risks/study notes: straightforward board list; no overlays or special flags visible.

## `sources/bpf-next/arch/arm/boot/dts/airoha/Makefile`
- Purpose: declares the Airoha EN7523 evaluation board DTB.
- Important symbols/config: `dtb-$(CONFIG_ARCH_AIROHA) += en7523-evb.dtb`.
- Dependencies/integration: tied directly to `CONFIG_ARCH_AIROHA`.
- Risks/study notes: single-target mapping only.

## `sources/bpf-next/arch/arm/boot/dts/allwinner/Makefile`
- Purpose: large board manifest for Allwinner sun4i/sun5i/sun6i/sun7i/sun8i/sun9i/suniv families, plus overlay-capable boards.
- Important symbols/config: many `dtb-$(CONFIG_MACH_SUN*)` lists, per-board `DTC_FLAGS_* := -@` for overlay symbol generation, and multi-DTB overlay bundles like `sun8i-h2-plus-orangepi-zero-interface-board-dtbs`.
- Dependencies/integration: consumed by Kbuild/dtc; board selection follows SoC-family `CONFIG_MACH_*` symbols rather than a single vendor-wide config.
- Risks/study notes: several DTB lists are visibly duplicated verbatim (`SUN4I`, `SUN5I`, `SUN6I`, `SUN7I`), which is likely redundant and worth auditing for duplicate build targets or maintenance drift.

## `sources/bpf-next/arch/arm/boot/dts/alphascale/Makefile`
- Purpose: declares the Alphascale ASM9260 devkit DTB.
- Important symbols/config: `dtb-$(CONFIG_MACH_ASM9260) += alphascale-asm9260-devkit.dtb`.
- Dependencies/integration: bound to `CONFIG_MACH_ASM9260`.
- Risks/study notes: the DTB line is duplicated exactly, suggesting redundant target emission.

## `sources/bpf-next/arch/arm/boot/dts/amazon/Makefile`
- Purpose: declares the Alpine DB DTB.
- Important symbols/config: `dtb-$(CONFIG_ARCH_ALPINE) += alpine-db.dtb`.
- Dependencies/integration: tied to `CONFIG_ARCH_ALPINE`.
- Risks/study notes: duplicated entry indicates possible copy/paste redundancy.

## `sources/bpf-next/arch/arm/boot/dts/amlogic/Makefile`
- Purpose: declares Amlogic Meson8/Meson8b/Meson8m2 board DTBs.
- Important symbols/config: one `dtb-$(CONFIG_MACH_MESON8)` list containing six boards.
- Dependencies/integration: gated by `CONFIG_MACH_MESON8`.
- Risks/study notes: compact and normal; no overlay flags or duplicates visible here.

## `sources/bpf-next/arch/arm/boot/dts/arm/Makefile`
- Purpose: declares ARM reference/platform DTBs for Integrator, MPS2, RealView, Versatile, and Versatile Express.
- Important symbols/config: `dtb-$(CONFIG_ARCH_*)` lists for the reference boards and core tiles.
- Dependencies/integration: useful for bring-up and emulation-style platforms; wired directly to reference-platform Kconfig symbols.
- Risks/study notes: no special DTC flags; it is a clean board manifest.

## `sources/bpf-next/arch/arm/boot/dts/aspeed/Makefile`
- Purpose: large DTB manifest for ASPEED BMC/reference boards across AST2500/AST2600 and many vendor systems.
- Important symbols/config: one long `dtb-$(CONFIG_ARCH_ASPEED)` list covering EVBs and many server BMC designs.
- Dependencies/integration: all boards hinge on the single `CONFIG_ARCH_ASPEED` architecture selection.
- Risks/study notes: very high board count means this manifest is maintenance-heavy; any per-board special handling would have to live elsewhere since no flags are declared here.

## `sources/bpf-next/arch/arm/boot/dts/axis/Makefile`
- Purpose: declares the ARTPEC6 devboard DTB.
- Important symbols/config: `dtb-$(CONFIG_MACH_ARTPEC6) += artpec6-devboard.dtb`.
- Dependencies/integration: controlled by `CONFIG_MACH_ARTPEC6`.
- Risks/study notes: exact duplicate line present.

## `sources/bpf-next/arch/arm/boot/dts/broadcom/Makefile`
- Purpose: board manifest for multiple Broadcom ARM families, with overlay support for Raspberry Pi-class boards.
- Important symbols/config: many `dtb-$(CONFIG_ARCH_*)` lists; `DTC_FLAGS_* := -@` enables overlay symbol export for BCM283x/BCM2711 Raspberry Pi DTBs.
- Dependencies/integration: split across `CONFIG_ARCH_BCM2835`, `CONFIG_ARCH_BCMBCA`, `CONFIG_ARCH_BCM_5301X`, `CONFIG_ARCH_BCM_*` family symbols.
- Risks/study notes: overlay flags are ABI-relevant for downstream overlay users; otherwise this is a normal Kbuild board registry.

## `sources/bpf-next/arch/arm/boot/dts/calxeda/Makefile`
- Purpose: declares Highbank and ECX-2000 DTBs.
- Important symbols/config: `dtb-$(CONFIG_ARCH_HIGHBANK) += highbank.dtb ecx-2000.dtb`.
- Dependencies/integration: both boards are tied to `CONFIG_ARCH_HIGHBANK`.
- Risks/study notes: the pair is duplicated exactly.

## `sources/bpf-next/arch/arm/boot/dts/cirrus/Makefile`
- Purpose: declares CLPS711X and EP93XX DTBs.
- Important symbols/config: duplicated `ep7211-edb7211.dtb` under `CONFIG_ARCH_CLPS711X`; EP93XX list includes `ep93xx-edb9302.dtb`, `ep93xx-bk3.dtb`, `ep93xx-ts7250.dtb`.
- Dependencies/integration: split by `CONFIG_ARCH_CLPS711X` and `CONFIG_ARCH_EP93XX`.
- Risks/study notes: visible duplicate CLPS711X entry is likely redundant.

## `sources/bpf-next/arch/arm/boot/dts/cnxt/Makefile`
- Purpose: declares the Digicolor Equinox DTB.
- Important symbols/config: `dtb-$(CONFIG_ARCH_DIGICOLOR) += cx92755_equinox.dtb`.
- Dependencies/integration: tied to `CONFIG_ARCH_DIGICOLOR`.
- Risks/study notes: duplicated entry.

## `sources/bpf-next/arch/arm/boot/dts/gemini/Makefile`
- Purpose: declares Gemini board DTBs.
- Important symbols/config: `dtb-$(CONFIG_ARCH_GEMINI)` list with ten boards/NAS/router targets.
- Dependencies/integration: enabled by `CONFIG_ARCH_GEMINI`.
- Risks/study notes: no special flags or obvious anomalies.

## `sources/bpf-next/arch/arm/boot/dts/hisilicon/Makefile`
- Purpose: declares DTBs for multiple HiSilicon ARM families and boards.
- Important symbols/config: separate `dtb-$(CONFIG_ARCH_*)` entries for `HI3xxx`, `HIP01`, `HIP04`, `HISI`, `HIX5HD2`, and `SD5203`.
- Dependencies/integration: maps vendor subfamilies to one board each in this subset.
- Risks/study notes: straightforward, no overlay metadata visible.

## `sources/bpf-next/arch/arm/boot/dts/hpe/Makefile`
- Purpose: declares the HPE GXP BMC DTB.
- Important symbols/config: `dtb-$(CONFIG_ARCH_HPE_GXP) += hpe-bmc-dl360gen10.dtb`.
- Dependencies/integration: tied to `CONFIG_ARCH_HPE_GXP`.
- Risks/study notes: single-target mapping.

## `sources/bpf-next/arch/arm/boot/dts/intel/Makefile`
- Purpose: dispatches Intel-related ARM DTS subtrees.
- Important symbols/config: `subdir-y += axm ixp pxa socfpga`.
- Dependencies/integration: child Makefiles hold the actual DTB lists.
- Risks/study notes: index only.

## `sources/bpf-next/arch/arm/boot/dts/intel/axm/Makefile`
- Purpose: declares the Axxia AXM5516 Amarillo DTB.
- Important symbols/config: `dtb-$(CONFIG_ARCH_AXXIA) += axm5516-amarillo.dtb`.
- Dependencies/integration: tied to `CONFIG_ARCH_AXXIA`.
- Risks/study notes: duplicated entry.

## `sources/bpf-next/arch/arm/boot/dts/intel/ixp/Makefile`
- Purpose: declares Intel IXP42x/43x/46x board DTBs.
- Important symbols/config: one `dtb-$(CONFIG_ARCH_IXP4XX)` list with routers, NAS devices, and Intel/Gateworks reference boards.
- Dependencies/integration: all targets hang off `CONFIG_ARCH_IXP4XX`.
- Risks/study notes: plain manifest; no special DTC flags.

## `sources/bpf-next/arch/arm/boot/dts/intel/pxa/Makefile`
- Purpose: declares PXA300 Raumfeld device DTBs.
- Important symbols/config: `dtb-$(CONFIG_ARCH_PXA)` list with connector/controller/speaker variants.
- Dependencies/integration: enabled by `CONFIG_ARCH_PXA`.
- Risks/study notes: no anomalies visible.

## `sources/bpf-next/arch/arm/boot/dts/intel/socfpga/Makefile`
- Purpose: declares a broad set of SoCFPGA Arria/Cyclone/VT DTBs.
- Important symbols/config: `dtb-$(CONFIG_ARCH_INTEL_SOCFPGA)` includes vendor carrier variants, multiple boot-media-specific Mercury/SocDK images, and generic dev boards.
- Dependencies/integration: single arch config gates all listed boards.
- Risks/study notes: naming suggests build outputs are part of boot-media selection workflows; the manifest is large but structurally straightforward.

## `sources/bpf-next/arch/arm/boot/dts/marvell/Makefile`
- Purpose: declares DTBs for Marvell MMP, Orion5x, Armada 370/375/38x/39x/XP, Dove, and Kirkwood platforms.
- Important symbols/config: multiple `dtb-$(CONFIG_MACH_* / CONFIG_ARCH_*)` lists spanning reference boards, NAS devices, routers, and carrier boards.
- Dependencies/integration: uses both machine-specific and arch-family config symbols; this mirrors the mixed legacy/multiplatform structure of ARM Marvell support.
- Risks/study notes: large manifest with no special flags; study the config-symbol split because different board groups are enabled at different granularity.

## `sources/bpf-next/arch/arm/boot/dts/mediatek/Makefile`
- Purpose: declares Mediatek ARM board DTBs across phone/tablet SoCs and MT76xx/MT81xx reference boards.
- Important symbols/config: one `dtb-$(CONFIG_ARCH_MEDIATEK)` list covering `mt2701`, `mt6572`, `mt6580`, `mt6582`, `mt6589`, `mt6592`, `mt7623*`, `mt7629`, `mt8127`, `mt8135`.
- Dependencies/integration: a single architecture config exposes all listed boards.
- Risks/study notes: plain board manifest; no overlay flags or duplicates visible in this subset.
