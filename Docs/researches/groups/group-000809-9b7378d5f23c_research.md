## `sources/bpf-next/arch/powerpc/boot/cuboot-85xx.c`
Purpose: old U-Boot compatibility wrapper for 85xx boards. Key symbols: static `bd`, `platform_fixups()`, `platform_init()`, `CUBOOT_INIT()`. Dependencies: `ppcboot.h` for `bd_t`, DT helpers from `ops.h`, FDT/serial init. Role: copies firmware board data, initializes the embedded DTB, then fixes memory, four MAC aliases, CPU clocks, and `soc`/child `serial` bus clock properties. Risks/study: clock values come directly from `bd`; the `soc` lookup is intentionally fuzzy because DTS node names encode model numbers, so mismatched DT layout or aliases causes partial fixups.

## `sources/bpf-next/arch/powerpc/boot/cuboot-8xx.c`
Purpose: old U-Boot wrapper for 8xx. Key symbols: `platform_fixups()` updates memory, two MACs via `dt_fixup_mac_addresses()`, CPU clocks, and `/soc/cpm` plus `/soc/cpm/brg` clock-frequency. Dependencies: `cuboot.h`, `ppcboot.h`, generic DT helpers. Role: firmware-to-DT bridge for non-DT-aware bootloaders. Risks/study: hardcodes timebase as `busfreq / 16` and assumes exact CPM node paths.

## `sources/bpf-next/arch/powerpc/boot/cuboot-amigaone.c`
Purpose: minimal old U-Boot wrapper for AmigaOne. Key symbols: `platform_fixups()` only adjusts memory and CPU clocks; `platform_init()` performs standard cuboot/FDT/serial setup. Dependencies: `cuboot.h`, `ppcboot.h`, DT helpers. Role: very small board shim with no MAC or peripheral-specific patching. Risks/study: relies entirely on embedded DT correctness beyond RAM/clock values.

## `sources/bpf-next/arch/powerpc/boot/cuboot-bamboo.c`
Purpose: Bamboo board entrypoint using old U-Boot board info. Key symbols: `platform_init()` calls `CUBOOT_INIT()` then `bamboo_init(&bd.bi_enetaddr, &bd.bi_enet1addr)`. Dependencies: `44x.h` board helper, `ppcboot.h`, cuboot data copy. Role: delegates almost all board work to shared `bamboo_init()`. Risks/study: this file itself contains no validation; correctness depends on `bamboo_init()` and passed MAC pointers.

## `sources/bpf-next/arch/powerpc/boot/cuboot-ebony.c`
Purpose: Ebony wrapper on top of shared 44x support. Key symbols: `platform_init()` copies `bd` then calls `ebony_init()` with two MAC addresses. Dependencies: `44x.h` shared board init, `ppcboot.h`. Role: thin adapter from old U-Boot board info to common Ebony boot logic. Risks/study: all fixup behavior lives outside this file.

## `sources/bpf-next/arch/powerpc/boot/cuboot-katmai.c`
Purpose: Katmai-specific old U-Boot wrapper for 440SP-like hardware. Key symbols: `BSS_STACK(4096)`, `katmai_fixups()`, `platform_init()`. Dependencies: DCR/register helpers, 4xx/44x clock and memory fixup helpers, DT helpers. Role: sets fixed `sysclk`, reuses `ibm440spe_fixup_clocks()`, fixes memory size, one MAC by index, and EBC ranges. Risks/study: hardcoded clocks and the comment explicitly notes reused 440GX-like logic rather than exact 440SP-specific handling.

## `sources/bpf-next/arch/powerpc/boot/cuboot-pq2.c`
Purpose: old U-Boot wrapper for PowerQUICC II with extra localbus/PCI hardware reconciliation. Key symbols: `update_cs_ranges()`, `fixup_pci()`, `pq2_platform_fixups()`, `cs_ranges_buf`, `pci_ranges_buf`. Dependencies: big-/little-endian MMIO from `io.h`, Freescale IMMR discovery from `fsl-soc.h`, DT translation helpers, `ppcboot.h`. Role: beyond normal RAM/MAC/clock fixups, it rewrites localbus chip-select registers from DT `ranges` and repairs PCI host bridge setup to match DT when old firmware did not. Risks/study: this is highly ABI/hardware-sensitive code with strict assumptions about `#address-cells`, `ranges`, power-of-two sizes, contiguous PCI memory windows, and register layouts; on mismatch it falls back with console warnings rather than partial repair.

## `sources/bpf-next/arch/powerpc/boot/cuboot-rainier.c`
Purpose: Rainier 44x wrapper. Key symbols: `rainier_fixups()` sets clocks, EBC ranges, Denali memory size, and two MAC aliases; `platform_ops.exit = ibm44x_dbcr_reset`. Dependencies: 4xx/44x helpers, cuboot board data, serial/FDT init. Role: board-specific fixup registration plus reset hook. Risks/study: uses fixed oscillator/UART reference values and assumes alias-based Ethernet naming.

## `sources/bpf-next/arch/powerpc/boot/cuboot-sam440ep.c`
Purpose: Sam440ep cuboot wrapper. Key symbols: `sam440ep_fixups()` sets 440EP clocks, SDRAM size, quiesces two Ethernet controllers at hardcoded MMIO addresses, then patches MACs. Dependencies: 4xx/44x helpers, `dt_fixup_mac_addresses()`. Role: shared boot path plus extra pre-kernel Ethernet shutdown. Risks/study: hardcoded controller addresses are board-specific and wrong DT/SoC variants would misbehave.

## `sources/bpf-next/arch/powerpc/boot/cuboot-sequoia.c`
Purpose: Sequoia board wrapper. Key symbols and role mirror Rainier: `sequoia_fixups()` fixes 440EP clocks, EBC ranges, Denali memory size, and two MAC aliases, then `platform_init()` registers fixups and reset hook. Dependencies: 4xx/44x helpers. Risks/study: fixed frequency constants and alias-based NIC lookup.

## `sources/bpf-next/arch/powerpc/boot/cuboot-taishan.c`
Purpose: Taishan wrapper for 440GX-class hardware. Key symbols: `taishan_fixups()`, `BSS_STACK(4096)`, `TARGET_440GX`. Dependencies: DCR/4xx helpers, cuboot board data, DT alias MAC fixups. Role: sets fixed `sysclk`, 440GX clocks, SDRAM size, two MAC aliases, and EBC ranges. Risks/study: comment admits `sysclk` should come from FPGA registers; current hardcoded clocking is a board assumption.

## `sources/bpf-next/arch/powerpc/boot/cuboot-warp.c`
Purpose: Warp 44x wrapper. Key symbols: `warp_fixups()` and `platform_init()`. Dependencies: `ibm440ep_fixup_clocks()`, SDRAM/EBC helpers, MAC alias fixup. Role: minimal board-specific setup with reset hook. Risks/study: only one MAC is patched; clocks are fully hardcoded.

## `sources/bpf-next/arch/powerpc/boot/cuboot-yosemite.c`
Purpose: Yosemite wrapper. Key symbols: `yosemite_fixups()` sets 440EP clocks, SDRAM size, quiesces two Ethernet MACs, and fixes two MAC aliases. Dependencies: 4xx/44x helpers. Role: similar to Sam440ep, but with different bus clock constant. Risks/study: hardcoded MMIO quiesce addresses and fixed clock inputs.

## `sources/bpf-next/arch/powerpc/boot/cuboot.c`
Purpose: shared old-U-Boot bootstrap logic. Key symbols: `cuboot_init()` populates `loader_info` from incoming registers and initializes the simple allocator below end-of-wrapper memory. Dependencies: linker symbols `_end`, global `loader_info`, `simple_alloc_init()`. Role: common substrate used by `CUBOOT_INIT()` wrappers before board-specific fixups. Risks/study: assumes register convention `r4..r7` contain initrd/cmdline bounds and reserves a fixed 1 MiB tail from available RAM.

## `sources/bpf-next/arch/powerpc/boot/cuboot.h`
Purpose: cuboot public interface and convenience macro. Key symbols: `cuboot_init()` declaration and `CUBOOT_INIT()` macro copying `bd_t` from `r3` then calling `cuboot_init()`. Dependencies: local static `bd` variable must exist in each user file. Role: centralizes old-U-Boot calling convention handling. Risks/study: macro hides register usage and copies raw firmware memory without validation.

## `sources/bpf-next/arch/powerpc/boot/dcr.h`
Purpose: DCR access and register-definition header for 4xx/44x boot code. Key symbols: `mfdcr/mtdcr/mfdcrx/mtdcrx`, SDRAM/EBC/CPC/CPR/SDR accessor macros, many register/bit definitions. Dependencies: inline assembly and PowerPC DCR architecture. Role: binary-tooling-critical hardware ABI surface used by memory/clock/console fixup code. Risks/study: values are architecture-specific; wrong SoC use or endian misunderstanding would directly corrupt low-level register programming.

## `sources/bpf-next/arch/powerpc/boot/decompress.c`
Purpose: pre-boot wrapper around kernel decompression backends. Key symbols: `partial_decompress()`, `flush()`, `print_err()`, globals `decompressed_bytes`, `limit`, `skip`, `output_buffer`; conditional inclusion of `decompress_inflate.c` and `decompress_unxz.c`. Dependencies: build-time `CONFIG_KERNEL_GZIP`/`CONFIG_KERNEL_XZ`, copied decompressor sources, `memcpy`, `printf`. Role: supports probing ELF headers and decompressing either the whole kernel or a skipped subrange. Risks/study: “fake error” abortion is intentional when `limit` is reached; callers must distinguish it from real decompressor errors.

## `sources/bpf-next/arch/powerpc/boot/devtree.c`
Purpose: generic device-tree manipulation and address translation helpers for bootwrapper fixups. Key symbols: `dt_fixup_memory()`, `dt_fixup_cpu_clocks()`, MAC fixup helpers, `dt_get_reg_format()`, `dt_xlate_reg()`, `dt_xlate_addr()`, `dt_is_compatible()`, `dt_get_virtual_reg()`. Dependencies: abstract DT ops from `ops.h`, endian helpers from `of.h`, shared static `prop_buf`. Role: core library every platform file uses to patch FDT properties and map `reg`/`ranges` to physical/virtual addresses. Risks/study: translation logic explicitly excludes PCI-special encodings and only tracks range starts, not whole interval semantics; shared `prop_buf` also makes the helpers non-reentrant.

## `sources/bpf-next/arch/powerpc/boot/div64.S`
Purpose: assembly helpers for 64/32 division and 64-bit shifts on 32-bit PowerPC boot code. Key symbols: `__div64_32`, `__ashrdi3`, `__ashldi3`, `__lshrdi3`. Dependencies: `ppc_asm.h`, compiler runtime expectations. Role: supplies arithmetic primitives used by formatting and other C code when libgcc is unavailable. Risks/study: `__div64_32` assumes the high 32 bits of the dividend are initially non-zero; behavior is ABI-critical.

## `sources/bpf-next/arch/powerpc/boot/dts/Makefile`
Purpose: build-rule stub for boot DTBs. Key symbols/config: `subdir-y += fsl`, `dtb-$(CONFIG_OF_ALL_DTBS)` from local `*.dts`. Dependencies: kbuild `$(src)`/`wildcard`/`patsubst`. Role: includes the Freescale subdirectory and optionally builds all local DTBs. Risks/study: only wiring, no per-board selection logic here.

## `sources/bpf-next/arch/powerpc/boot/dts/fsl/Makefile`
Purpose: Freescale DTB build list. Key symbols/config: `dtb-$(CONFIG_OF_ALL_DTBS)` over all local DTS files. Dependencies: kbuild macros. Role: subdir companion to the parent DT makefile. Risks/study: wildcard-based inclusion means any DTS dropped here becomes part of “all DTBs”.

## `sources/bpf-next/arch/powerpc/boot/ebony.c`
Purpose: shared Ebony board support. Key symbols: `ebony_flashsel_fixup()`, `ebony_fixups()`, `ebony_init()`, FPGA/flash DT paths, `ebony_mac0/1`. Dependencies: 4xx/44x helpers, MMIO access from `io.h`, DT ops. Role: board-common implementation used by cuboot/treeboot Ebony variants; fixes clocks, RAM, MACs, EBC ranges, and adjusts small-flash `reg` based on FPGA strap state. Risks/study: DT path strings are hardcoded and failures are fatal; the flash address inversion depends on board-specific IBM-endian bit semantics.

## `sources/bpf-next/arch/powerpc/boot/elf.h`
Purpose: local ELF type and constant definitions plus parser prototypes. Key symbols: `Elf32_*`, `Elf64_*`, `PT_*`, `ET_*`, `EM_PPC*`, `struct elf_info`, `parse_elf32/64()`. Dependencies: none beyond C types. Role: minimal binary-format ABI layer for the bootwrapper loader. Risks/study: this is intentionally partial, focused on headers/program headers only.

## `sources/bpf-next/arch/powerpc/boot/elf_util.c`
Purpose: validate and extract load metadata from ELF32/ELF64 kernel images. Key symbols: `parse_elf64()`, `parse_elf32()`. Dependencies: `elf.h`, endianness chosen at compile time for ELF64 and fixed big-endian for ELF32 PPC. Role: used by `main.c` before allocating/decompressing the kernel payload. Risks/study: only the first `PT_LOAD` segment is considered, which matches the boot image format assumption but is not a general ELF loader.

## `sources/bpf-next/arch/powerpc/boot/ep8248e.c`
Purpose: Embedded Planet EP8248E wrapper for PlanetCore firmware. Key symbols: `table`, `mem_size`, `platform_fixups()`, `planetcore_prepare_table()`. Dependencies: PlanetCore parsing helpers, `pq2_fixup_clocks()`, FDT/serial init. Role: reads key/value firmware table, sizes RAM, sets allocator, exports MACs and stdout path, and fixes PQ2 clocks from the crystal key. Risks/study: if required PlanetCore keys are missing, boot continues with partial DT setup.

## `sources/bpf-next/arch/powerpc/boot/ep88xc.c`
Purpose: Embedded Planet EP88xC wrapper for PlanetCore firmware. Key symbols and flow match `ep8248e.c`, but clock repair uses `mpc885_fixup_clocks()`. Dependencies: PlanetCore helpers and `mpc8xx` support. Role: firmware table to DT bridge for an 8xx platform. Risks/study: missing `MB_RAM` key aborts allocator setup early; clock fixup failure is logged but not fatal.

## `sources/bpf-next/arch/powerpc/boot/epapr-wrapper.c`
Purpose: tiny wrapper that exposes `platform_init()` and forwards to `epapr_platform_init()`. Key symbols: only `platform_init()`. Dependencies: external `epapr_platform_init`. Role: build/link indirection for ePAPR platform boot. Risks/study: none beyond delegation.

## `sources/bpf-next/arch/powerpc/boot/epapr.c`
Purpose: bootwrapper path for ePAPR-compliant firmware. Key symbols: `EPAPR_SMAGIC`, `EPAPR_EMAGIC`, `epapr_magic`, `ima_size`, `fdt_addr`, `platform_fixups()`, `epapr_platform_init()`. Dependencies: `libfdt`, allocator, FDT init, serial console. Role: validates the ePAPR boot register contract, uses the supplied FDT directly, and warns if image or DT lie outside the IMA. Risks/study: reserve entries are explicitly unprocessed; failures are mostly warnings unless magic is wrong.

## `sources/bpf-next/arch/powerpc/boot/fixed-head.S`
Purpose: trivial fixed entry stub. Key symbols: `_zimage_start` branches to `_zimage_start_lib`. Dependencies: linker symbol resolution. Role: minimal head for platforms not needing pre-entry register/MMU work. Risks/study: no setup or validation is performed.

## `sources/bpf-next/arch/powerpc/boot/fixup-headers.sed`
Purpose: build-time sed script that rewrites copied decompressor sources/headers to fit bootwrapper constraints. Key transformations: removes `linux/decompress/mm.h`, rewrites zlib include paths, maps `linux/kernel.h` to `stddef.h`, strips `__used`, rewrites other `<linux/...>` includes. Dependencies: decompressor copy step. Role: keeps decompression sources self-contained in pre-boot build. Risks/study: brittle to upstream include layout changes.

## `sources/bpf-next/arch/powerpc/boot/fsl-soc.c`
Purpose: locate Freescale IMMR base from the device tree. Key symbols: `prop_buf`, `fsl_get_immr()`. Dependencies: DT lookup/translation helpers and `printf` for diagnostics. Role: shared helper used by MPC8xx/PQ2 and PCI/localbus fixup code before touching SoC registers. Risks/study: expects specific `/soc` `ranges` shape with zero child base; on mismatch returns `NULL` and callers must handle it.

## `sources/bpf-next/arch/powerpc/boot/fsl-soc.h`
Purpose: header exposing `fsl_get_immr()`. Dependencies: `types.h`. Role: narrow API for Freescale SoC register-base discovery. Risks/study: none.

## `sources/bpf-next/arch/powerpc/boot/gamecube-head.S`
Purpose: GameCube boot entry that normalizes MMU/BAT/cache state before entering common bootwrapper code. Key symbols: `_zimage_start`, `_mmu_off`, `_mmu_on`; direct SPR writes for BATs/HID0. Dependencies: `ppc_asm.h` and GameCube physical map assumptions. Role: low-level bootstrap ABI for Nintendo firmware/environment. Risks/study: hardcoded BAT mappings and cache control are platform-specific and unsafe outside this memory map.

## `sources/bpf-next/arch/powerpc/boot/gamecube.c`
Purpose: GameCube platform init. Key symbols: `BSS_STACK(8192)`, `platform_init()`, `ug_probe()`. Dependencies: simple allocator, FDT init, USB Gecko console support. Role: sets a fixed 16 MiB heap below `_end`, loads embedded DTB, optionally routes console output to USB Gecko. Risks/study: no serial/FW console fallback is installed here.

## `sources/bpf-next/arch/powerpc/boot/hack-coff.c`
Purpose: host-side utility that patches XCOFF headers for Open Firmware loaders. Key symbols: `main()`, big-endian accessor macros, `AOUT_MAGIC`, XCOFF structs from `rs6000.h`. Dependencies: POSIX I/O and RS/6000 XCOFF layout. Role: post-processes generated images by filling section numbers in the optional header and setting magic. Risks/study: in-place mutation tool with minimal validation; note the `perror(av[2])` line looks suspicious because usage only takes one file argument.

## `sources/bpf-next/arch/powerpc/boot/holly.c`
Purpose: minimal platform init for Holly. Key symbols: `BSS_STACK(4096)`, `platform_init()`. Dependencies: simple allocator, FDT init, serial console. Role: fixed-RAM boot path without firmware-specific fixups. Risks/study: assumes 128 MiB top-of-RAM constant.

## `sources/bpf-next/arch/powerpc/boot/install.sh`
Purpose: `make install` helper script for PPC boot images. Key behavior: renames existing installed image/System.map to `.old`, copies new image and map, warns if `INSTALLKERNEL` is unavailable. Dependencies: shell utilities `basename`, `mv`, `cp`, `cat`. Role: deployment convenience, not runtime logic. Risks/study: blindly writes to `$4`; no fsync/signing/bootloader integration.

## `sources/bpf-next/arch/powerpc/boot/io.h`
Purpose: low-level endian-aware MMIO accessors and memory barriers. Key symbols: `in_8/out_8`, `in_le16/be16`, `out_le16/be16`, `in_le32/be32`, `out_le32/be32`, `sync/eieio/barrier`. Dependencies: PowerPC inline assembly and trap-on-load semantics. Role: foundational hardware I/O ABI used throughout boot and some crypto-adjacent platform code. Risks/study: misuse of endian-specific accessor variants is a common source of subtle bugs.

## `sources/bpf-next/arch/powerpc/boot/libfdt-wrapper.c`
Purpose: adapter from bootwrapper DT ops to `libfdt`. Key symbols: `fdt_init()`, `expand_buf()`, `fdt_wrapper_*` functions, `check_err()`, `offset_devp()` encoding of node offsets as opaque pointers. Dependencies: `libfdt`, allocator hooks in `platform_ops`, DT op tables in `ops.h`. Role: relocates the embedded/supplied FDT into writable memory and exposes uniform DT operations to all fixup code. Risks/study: node handles are offset+1 pseudo-pointers, so they are only valid through this wrapper; buffer growth depends on `realloc`.

## `sources/bpf-next/arch/powerpc/boot/libfdt_env.h`
Purpose: `libfdt` environment shim for the bootwrapper build. Key symbols: integer limits, `uintptr_t`, `fdt16_t/fdt32_t/fdt64_t`, endian conversion macros using `of.h`. Dependencies: local `types.h`, `string.h`, `of.h`. Role: lets shared `libfdt` sources build in this freestanding environment. Risks/study: ties `libfdt` endianness helpers to the bootwrapper’s OF byte-order definitions.

## `sources/bpf-next/arch/powerpc/boot/main.c`
Purpose: central bootwrapper control flow. Key symbols: `prep_kernel()`, `prep_initrd()`, `prep_esm_blob()`, `prep_cmdline()`, global `platform_ops/dt_ops/console_ops/loader_info`, and `start()`. Dependencies: decompression, ELF parsing, allocator, console, DT ops, linker sections for kernel/DT/initrd/ESM. Role: imports loader command line, runs platform fixups, ensures `/chosen`, allocates/decompresses kernel, relocates initrd/ESM blob if needed, finalizes the DT, closes console, and jumps to the kernel entry with either flat tree or OF args. Risks/study: relocation logic assumes the decompressed kernel will occupy low memory up to `vmlinux.size`; several failure paths are fatal by design because there is no recovery environment.

## `sources/bpf-next/arch/powerpc/boot/microwatt.c`
Purpose: minimal Microwatt platform init. Key symbols: `platform_init()`, inline `mtmsrd` to disable interrupts and clear `MSR_RI`. Dependencies: allocator, FDT init, serial console. Role: prepares a safe state before vectors get overwritten, then uses fixed 16 MiB RAM sizing. Risks/study: very hardware-specific interrupt/MSR handling.

## `sources/bpf-next/arch/powerpc/boot/mktree.c`
Purpose: host-side tool that wraps a zImage into IBM eval-board “tree bootable” format. Key symbols: `boot_block_t`, `IMGBLK`, checksum loop in `main()`. Dependencies: POSIX file APIs, network byte-order helpers, assumption that zImage is ELF with a 64 KiB header to skip. Role: packaging tool, not runtime code. Risks/study: image format assumptions are explicit and rigid; checksum includes header plus payload blocks.

## `sources/bpf-next/arch/powerpc/boot/motload-head.S`
Purpose: MotLoad entry stub. Key symbols: `_zimage_start`; clears `MSR_EE`, sync/isync, branches to `_zimage_start_lib`. Dependencies: `ppc_asm.h`. Role: minimal interrupt-disable wrapper before shared boot logic. Risks/study: no MMU/cache normalization beyond interrupt masking.

## `sources/bpf-next/arch/powerpc/boot/mpc52xx-psc.c`
Purpose: MPC5200 PSC serial-console driver. Key symbols: PSC register offsets/flags, static `psc`, `psc_open/putc/tstc/getc`, `mpc5200_psc_console_init()`. Dependencies: MMIO helpers and `dt_get_virtual_reg()`. Role: plugs a PSC UART into the generic serial console framework. Risks/study: assumes firmware or platform setup already put the PSC in UART mode.

## `sources/bpf-next/arch/powerpc/boot/mpc8xx.c`
Purpose: 8xx clock-derivation and DT clock fixup helpers. Key symbols: `mpc885_get_clock()`, `mpc8xx_set_clocks()`, `mpc885_fixup_clocks()`, `MPC8XX_PLPRCR`. Dependencies: IMMR lookup, MMIO, DT ops. Role: reads PLL config from hardware and populates CPU/CPM/BRG clock properties. Risks/study: bounds-checks `MFI` minimally and otherwise trusts register encoding; failure to find IMMR returns zero and callers must degrade gracefully.

## `sources/bpf-next/arch/powerpc/boot/mpc8xx.h`
Purpose: public interface for 8xx clock helpers. Key symbols: declarations for `mpc8xx_set_clocks()`, `mpc885_get_clock()`, `mpc885_fixup_clocks()`. Role: shared header for PlanetCore and other 8xx platform wrappers. Risks/study: none.

## `sources/bpf-next/arch/powerpc/boot/mvme5100.c`
Purpose: minimal MVME5100 platform init. Key symbols: `BSS_STACK(4096)`, `platform_init()`. Dependencies: fixed-RAM assumption, allocator, FDT, serial. Role: simple board entry with 128 MiB memory ceiling. Risks/study: no firmware-derived sizing or fixups.

## `sources/bpf-next/arch/powerpc/boot/mvme7100.c`
Purpose: MotLoad-style wrapper for MVME7100 / 86xx. Key symbols: `bd`, `mvme7100_fixups()`, `BSS_STACK(16384)`, `CUBOOT_INIT()`. Dependencies: cuboot board info, DT helpers, serial/FDT init. Role: converts firmware MHz values to Hz, patches CPU/bus clocks, updates `/soc@f1000000` and serial clock properties, fixes RAM and four MAC aliases. Risks/study: DT paths are specific and mixed absolute forms (`/soc@f1000000` vs `/soc/serial@4500`).

## `sources/bpf-next/arch/powerpc/boot/ns16550.c`
Purpose: NS16550-compatible UART driver for the generic serial layer. Key symbols: register offsets, `reg_base`, `reg_shift`, `ns16550_console_init()`. Dependencies: DT `virtual-reg`, optional `reg-offset` and `reg-shift`, MMIO byte accessors. Role: maps DT-described UARTs into `console_ops`. Risks/study: open only resets FIFO; baud/programming is expected to be preconfigured by firmware.

## `sources/bpf-next/arch/powerpc/boot/of.c`
Purpose: boot path selector and OF-specific platform setup. Key symbols: `of_try_claim()`, `of_image_hdr()`, `of_platform_init()`, `platform_init()`, `claim_base`, `PROG_START`. Dependencies: Open Firmware client interface from `of.h`, console init, allocator hooks, ePAPR fallback. Role: chooses between classic Open Firmware (`r5` present) and ePAPR, and for OF installs platform malloc/exit/vmlinux allocation/image-header hooks. Risks/study: `claim_base` uses coarse 1 MiB stepping and firmware heuristics for older platforms.

## `sources/bpf-next/arch/powerpc/boot/of.h`
Purpose: declarations and endian helpers for Open Firmware client interface. Key symbols: `of_call_prom()`, `of_claim()`, `of_vmlinux_alloc()`, `of_finddevice/getprop/setprop`, `PROM_ERROR`, `cpu_to_be*`/`be*_to_cpu`. Dependencies: `swab.h` and basic types. Role: common OF ABI contract used by OF console, allocator, and DT access. Risks/study: endian macros are compile-time selected and central to all OF argument marshalling.

## `sources/bpf-next/arch/powerpc/boot/ofconsole.c`
Purpose: console backend using OF `/chosen/stdout`. Key symbols: `of_stdout_handle`, `of_console_open()`, `of_console_write()`, `of_console_init()`. Dependencies: `of_finddevice`, `of_getprop`, `of_call_prom("write",...)`. Role: installs `console_ops` for OF-native boot scenarios. Risks/study: only the `stdout` property is used; no input/editing support exists here.

## `sources/bpf-next/arch/powerpc/boot/oflib.c`
Purpose: Open Firmware client-interface implementation and old-OF compatibility helpers. Key symbols: `struct prom_args`, `of_call_prom()`, `of_claim()`, `of_vmlinux_alloc()`, `check_of_version()`, OF DT wrappers. Dependencies: low-level `prom` entry, endian conversions, allocator. Role: marshals service calls, handles special older firmware that requires separate memory/MMU `claim` and `map`, and exposes OF device-tree/property services. Risks/study: hard-coded service names/argument layouts are ABI-critical; `ADDR(x)` truncates to 32-bit, so pointer-size assumptions matter.

## `sources/bpf-next/arch/powerpc/boot/opal-calls.S`
Purpose: PowerNV OPAL call and kernel-entry assembly glue. Key symbols: `opal_kentry`, `opal_call`, `OPAL_CALL(...)` wrappers for console/poll/flush, endian fixup on return. Dependencies: OPAL API token header, PPC64 hypervisor return registers, global `opal` struct. Role: restores OPAL base/entry before kernel handoff and provides callable wrappers for early OPAL console I/O. Risks/study: endianness switching via `HSRR` is delicate and PPC64-specific.

## `sources/bpf-next/arch/powerpc/boot/opal.c`
Purpose: OPAL console backend and OPAL metadata discovery. Key symbols: global `struct opal opal`, `opal_con_id`, `opal_init()`, `opal_con_open/putc/close`, `opal_console_init()`. Dependencies: OPAL assembly wrappers, DT `/ibm,opal` node, `libfdt` environment. Role: enables early console on powernv systems and installs `platform_ops.kentry = opal_kentry` so the decompressed kernel regains OPAL entry registers. Risks/study: `putc` busy-waits on buffer space and polls events; error handling is minimal.

## `sources/bpf-next/arch/powerpc/boot/ops.h`
Purpose: central bootwrapper API surface. Key symbols: `platform_ops`, `dt_ops`, `console_ops`, `loader_info`, helper inlines (`finddevice`, `getprop`, `setprop`, alias/compat lookup, `malloc`, `fatal`), linker symbol externs, `BSS_STACK`, `partial_decompress()`. Dependencies: `types.h`, `string.h`, global linker-provided sections. Role: this is the integration hub that all platform, DT, console, and loader code shares. Risks/study: many helpers silently no-op when an ops table entry is absent, so missing initialization can fail softly until later.

## `sources/bpf-next/arch/powerpc/boot/page.h`
Purpose: page-size and alignment macros for the freestanding boot environment. Key symbols: `PAGE_SHIFT`, `PAGE_SIZE`, `PAGE_ALIGN`, `_ALIGN_UP/_DOWN`. Dependencies: none. Role: used by allocator, OF claim logic, and linker/heap calculations. Risks/study: compile-time constant page size is fixed at 4 KiB.

## `sources/bpf-next/arch/powerpc/boot/planetcore.c`
Purpose: PlanetCore firmware table parsing and DT fixup helpers. Key symbols: `planetcore_prepare_table()`, `planetcore_get_key/get_decimal/get_hex()`, `planetcore_set_mac_addrs()`, `planetcore_set_stdout_path()`, `mac_table`. Dependencies: local `strtoull`, DT helpers, property-path lookup. Role: converts newline-delimited `key=value` firmware data into memory/clock/MAC/console configuration for EP boards. Risks/study: parsing is intentionally simple and does not handle whitespace/sign/prefixes; MAC derivation depends on specific bit patterns in the `EA` tag.

## `sources/bpf-next/arch/powerpc/boot/planetcore.h`
Purpose: constants and prototypes for PlanetCore support. Key symbols: key names like `PLANETCORE_KEY_MB_RAM`, `PLANETCORE_KEY_MAC_ADDR`, `PLANETCORE_KEY_CRYSTAL_HZ`. Role: shared contract between platform wrappers and `planetcore.c`. Risks/study: none.

## `sources/bpf-next/arch/powerpc/boot/ppc_asm.h`
Purpose: shared low-level assembly definitions. Key symbols: register names, special SPR numbers, `FIXUP_ENDIAN`, `MFTBL/MFTBU`, `LOAD_REG_ADDR`. Dependencies: build config such as `CONFIG_PPC64_BOOT_WRAPPER` and `CONFIG_PPC_8xx`. Role: binary-interface foundation for entry heads, cache/timer code, OPAL calls, and string/misc assembly. Risks/study: macro behavior varies materially by build config and ABI.

## `sources/bpf-next/arch/powerpc/boot/ppcboot.h`
Purpose: old PPCBoot/U-Boot `bd_t` layout with target-dependent fields. Key symbols: `struct bd_info`, `TARGET_*`-controlled members like `bi_enet1addr`, `bi_cpmfreq`, `bi_plb_busfreq`, `bi_phynum`. Dependencies: compile-time target defines set by each wrapper before inclusion. Role: firmware ABI description for all `cuboot-*` files. Risks/study: structure layout changes with `TARGET_*` macros, so the right defines before include are mandatory.

## `sources/bpf-next/arch/powerpc/boot/pq2.c`
Purpose: PowerQUICC II clock derivation and DT clock fixups. Key symbols: `pq2_corecnf_map`, `pq2_get_clocks()`, `pq2_set_clocks()`, `pq2_fixup_clocks()`, `PQ2_SCCR`, `PQ2_SCMR`. Dependencies: IMMR discovery, MMIO, DT ops. Role: converts hardware PLL/bus divider state into system/core/timebase/BRG frequencies and writes them into the DT. Risks/study: unsupported `corecnf` mappings can force fallback or failure, and all math assumes the documented register encodings.

## `sources/bpf-next/arch/powerpc/boot/pq2.h`
Purpose: header for PQ2 clock helpers. Key symbols: declarations of `pq2_get_clocks()`, `pq2_set_clocks()`, `pq2_fixup_clocks()`. Role: shared interface for platform wrappers. Risks/study: none.

## `sources/bpf-next/arch/powerpc/boot/ps3-head.S`
Purpose: PS3 first-stage reset overlay and kernel reset-vector placeholder. Key symbols: `__system_reset_overlay`, `__system_reset_kernel`, `_zimage_start`; fixed 512-byte layout constraints. Dependencies: PPC64 assembly, build script copying these regions into ROM image offsets. Role: switches to 32-bit mode, parks the secondary thread, branches primary to the wrapper, and reserves a kernel reset-vector copy region. Risks/study: layout size is ABI-critical; comments document the exact copy semantics.

## `sources/bpf-next/arch/powerpc/boot/ps3-hvcall.S`
Purpose: PS3 hypervisor-call marshaling between 32-bit wrapper code and 64-bit LV1 ABI. Key symbols: macros for loading/storing 64-bit args, wrapper exports like `lv1_get_logical_ppe_id`, `lv1_get_repository_node_value`, `lv1_panic`. Dependencies: PPC64 hvcall instruction encoding and PS3 calling convention. Role: lets `ps3.c` issue LV1 calls from the 32-bit bootwrapper. Risks/study: register/stack marshaling is exacting and any calling-convention drift would be catastrophic.

## `sources/bpf-next/arch/powerpc/boot/ps3.c`
Purpose: standalone PS3 bootwrapper flow. Key symbols: LV1 function declarations, local `cmdline` section, `prep_cmdline()`, `ps3_exit()`, `ps3_repository_read_rm_size()`, `ps3_copy_vectors()`, `platform_init()`. Dependencies: LV1 hvcall wrappers, DT ops, linker-provided kernel/reset sections. Role: reads repository state for RAM size, fixes `/memory`, optionally exports attached initrd, finalizes the DT, copies reset vectors to 0x100, then jumps straight to kernel address 0. Risks/study: this bypasses generic `start()` entirely and has stubbed console output (`ps3_console_write` is empty), so diagnostics are limited.

## `sources/bpf-next/arch/powerpc/boot/pseries-head.S`
Purpose: pSeries entry stub. Key symbols: `_zimage_start` does `FIXUP_ENDIAN` then branches to `_zimage_start_lib`. Dependencies: `ppc_asm.h`. Role: endian normalization for pSeries before common boot code. Risks/study: extremely thin by design.

## `sources/bpf-next/arch/powerpc/boot/redboot-83xx.c`
Purpose: RedBoot firmware wrapper for 83xx-like systems. Key symbols: static `bd`, `platform_fixups()`, `platform_init()`, `BSS_STACK(4096)`, `bd.bi_tag` validation. Dependencies: `redboot.h`, DT helpers, allocator, serial/FDT init. Role: copies RedBoot board info, validates the `BDID` tag, sizes the heap from memory bounds, patches RAM/MAC/clocks/BRG clock, and imports the RedBoot command line. Risks/study: if the tag is wrong, `platform_init()` silently returns, leaving the wrapper effectively uninitialized.

## `sources/bpf-next/arch/powerpc/boot/redboot-8xx.c`
Purpose: RedBoot wrapper for 8xx. Key symbols and behavior mirror `redboot-83xx.c`: board-info copy, `BDID` validation, memory/MAC/clock fixups, BRG clock property, and loader command-line import. Dependencies: `redboot.h`, DT ops. Risks/study: same silent early return on invalid board tag.

## `sources/bpf-next/arch/powerpc/boot/redboot.h`
Purpose: RedBoot `bd_t` firmware ABI description. Key symbols: `struct bd_info`, `BI_REV`, compatibility aliases `bi_pci_busfreq`, `bi_immr_base`. Dependencies: none local. Role: layout contract for RedBoot platform wrappers. Risks/study: fields are broader than any one platform uses, so wrappers must know which members are meaningful.

## `sources/bpf-next/arch/powerpc/boot/reg.h`
Purpose: lightweight SPR/PVR access helpers. Key symbols: `mfpvr()`, `mfspr`, `mtspr`, `get_sp()`, `__stack_pointer`. Dependencies: inline assembly and PowerPC SPR numbering. Role: used in boot diagnostics, CPU-ID setup, and low-level helpers. Risks/study: `get_sp()` exposes the raw register variable, which is useful but architecture-coupled.

## `sources/bpf-next/arch/powerpc/boot/rs6000.h`
Purpose: local RS/6000 XCOFF structure definitions for host tools. Key symbols: file/aout/section/symbol/reloc structs and constants like `U802TOCMAGIC`, `STYP_LOADER`. Dependencies: none runtime. Role: supports `hack-coff.c` and documents the XCOFF header layout the tool patches. Risks/study: host-tool-only and not kernel-runtime code.

## `sources/bpf-next/arch/powerpc/boot/serial.c`
Purpose: generic serial-console multiplexer and command-line editor. Key symbols: `serial_open/write/edit_cmdline/close`, `serial_get_stdout_devp()`, `serial_console_init()`, `serial_cd`. Dependencies: DT lookup via `/chosen`, `dt_is_compatible()`, per-driver init functions for NS16550/CPM/PSC/OPAL, `udelay`. Role: discovers the DT-selected stdout serial device and installs the corresponding console backend into `console_ops`. Risks/study: output path ignores the passed length and writes until NUL; this is fine for local `printf` strings but not a general binary-safe write API.

## `sources/bpf-next/arch/powerpc/boot/simple_alloc.c`
Purpose: tiny malloc/free/realloc implementation for the bootwrapper. Key symbols: `struct alloc_info`, `simple_malloc/free/realloc`, `simple_alloc_init()`, flags `ENTRY_BEEN_USED/ENTRY_IN_USE`. Dependencies: alignment macros, `memcpy/memset`, `platform_ops`. Role: installs heap hooks used by FDT relocation, initrd moves, and generic temporary allocations. Risks/study: it never coalesces blocks and reused entries keep their original size/base, so fragmentation behavior is simple but limited.

## `sources/bpf-next/arch/powerpc/boot/simpleboot.c`
Purpose: fallback platform for environments with only an embedded DTB and no firmware configuration. Key symbols: weak `platform_specific_init()`, `platform_init()`, direct `libfdt` parsing of `/`, `/memory`, and CPU `timebase-frequency`. Dependencies: `libfdt`, allocator, FDT wrapper, optional board hook, serial console discovery. Role: derives RAM size and timebase solely from the embedded DTB, then enters the normal FDT/serial path. Risks/study: only supports memory based at address 0 and truncates memory to <4 GiB on 32-bit builds.

## `sources/bpf-next/arch/powerpc/boot/stdbool.h`
Purpose: stub `stdbool.h` for copied decompressor code. Key content: includes `types.h`. Role: compatibility shim in the freestanding build. Risks/study: `types.h` later redefines `bool`, so this is not a standard C library header, just enough for local use.

## `sources/bpf-next/arch/powerpc/boot/stdint.h`
Purpose: stub `stdint.h` for copied decompressor code. Key content: includes `types.h`. Role: compatibility shim. Risks/study: exposes only what `types.h` defines.

## `sources/bpf-next/arch/powerpc/boot/stdio.c`
Purpose: freestanding formatted-output/string helper implementation. Key symbols: `strnlen`, `strrchr`, `do_div`, `vsprintf`, `sprintf`, `printf`, internal `number()`, `sprint_buf`. Dependencies: assembly `__div64_32` on 32-bit, `console_ops.write`. Role: provides all bootwrapper diagnostics and string formatting without libc. Risks/study: `printf` uses a fixed 1024-byte static buffer, so long messages truncate/overflow risk is tied to `vsprintf` behavior.

## `sources/bpf-next/arch/powerpc/boot/stdio.h`
Purpose: freestanding stdio declarations and errno constants. Key symbols: `printf`, `sprintf`, `vsprintf`, `ENOMEM/EINVAL/ENOSPC`, `fprintf` macro mapping to `printf`. Role: small API surface for boot code and host-utility-adjacent freestanding C. Risks/study: `fprintf` is nonstandard here.

## `sources/bpf-next/arch/powerpc/boot/stdlib.c`
Purpose: minimal `strtoull()` implementation for boot code. Key behavior: parses unsigned digits for base 2..36, with no whitespace/sign/`0x`/auto-base handling. Dependencies: `stdlib.h`. Role: used by PlanetCore parsing and some treeboot code. Risks/study: deliberately incomplete parsing semantics are called out in the comment.

## `sources/bpf-next/arch/powerpc/boot/stdlib.h`
Purpose: declaration for local `strtoull()`. Role: tiny freestanding stdlib shim. Risks/study: none.

## `sources/bpf-next/arch/powerpc/boot/string.S`
Purpose: assembly implementations of libc-like string/memory primitives and `flush_cache()`. Key symbols: `strcpy/strncpy/strcat/strcmp/...`, `memcpy/memmove/backwards_memcpy/memset`, `flush_cache`. Dependencies: `ppc_asm.h`. Role: core runtime support for the bootwrapper in a libc-free environment, plus cache maintenance before kernel entry. Risks/study: these routines are performance-tuned and architecture-specific; `flush_cache()` correctness is critical for self-modified/copied code.

## `sources/bpf-next/arch/powerpc/boot/string.h`
Purpose: declarations for local string/memory primitives. Role: freestanding API header consumed across boot code. Risks/study: prototypes use `unsigned long` for `memcpy/memmove` length to match local assembly.

## `sources/bpf-next/arch/powerpc/boot/swab.h`
Purpose: inline byte-swap helpers. Key symbols: `swab16/32/64`. Dependencies: `u16/u32/u64` types. Role: building block for OF/libfdt/XZ endian conversions. Risks/study: none.

## `sources/bpf-next/arch/powerpc/boot/treeboot-akebono.c`
Purpose: PIBS/treeboot path for IBM AKEBONO. Key symbols: memory-rank probing via `mfdcrx(DDR3_MR0CF + i)`, `ibm_akebono_fixups()`, `local-mac-addr=` command-line stripping, `fdt_set_boot_cpuid_phys()`. Dependencies: DCR helpers, `libfdt`, 44x reset helper, local `strtoull`, serial/FDT init. Role: derives RAM size from DDR controller registers, extracts an optional MAC from PIBS userdata, fixes memory and SD controller behavior, and sets boot CPU ID in the DT. Risks/study: command-line surgery is manual, register constants are hardware-specific, and MAC is only applied if `/plb/opb/ethernet` exists.

## `sources/bpf-next/arch/powerpc/boot/treeboot-bamboo.c`
Purpose: Bamboo treeboot variant using PIBS memory-mapped MAC strings. Key symbols: `PIBS_MAC0/PIBS_MAC1`, `read_pibs_mac()`, `platform_init()`. Dependencies: local `strtoull`, `bamboo_init()`. Role: fixed-RAM boot path that reads two MAC addresses from fixed firmware memory and delegates to shared Bamboo init. Risks/study: assumes those addresses contain printable hex strings in the expected format.

## `sources/bpf-next/arch/powerpc/boot/treeboot-currituck.c`
Purpose: Currituck treeboot path. Key symbols: DDR-rank memory probe, `ibm_currituck_fixups()` editing PCI `dma-ranges`, `fdt_set_boot_cpuid_phys()`. Dependencies: DCR helpers, `libfdt`, 44x reset helper. Role: sizes RAM from controller state, fixes `/memory`, and updates each PCI node’s `dma-ranges` limit to match actual RAM. Risks/study: assumes a 7-cell `dma-ranges` layout and logs-but-continues if retrieval fails.

## `sources/bpf-next/arch/powerpc/boot/treeboot-ebony.c`
Purpose: treeboot Ebony entrypoint. Key symbols: `OPENBIOS_MAC_BASE`, `OPENBIOS_MAC_OFFSET`, `platform_init()`. Dependencies: fixed-RAM heap and shared `ebony_init()`. Role: passes firmware MAC locations directly to common Ebony logic. Risks/study: hardcoded OpenBIOS addresses and 128 MiB RAM assumption.

## `sources/bpf-next/arch/powerpc/boot/treeboot-iss4xx.c`
Purpose: ISS 4xx treeboot path. Key symbols: `ibm4xx_memstart`, `iss_4xx_fixups()`, `iss_4xx_vmlinux_alloc()`, boot CPU ID setup. Dependencies: 4xx SDRAM fixup helper, `libfdt`, 44x reset helper. Role: either trusts `/memory/reg` or probes SDRAM size, remembers kernel load address from DT memory start, and forces `platform_ops.vmlinux_alloc` to place the kernel there. Risks/study: comments note assumptions about `#address-cells = 2` and `#size-cells = 1`; allocation policy is very platform-specific.

## `sources/bpf-next/arch/powerpc/boot/types.h`
Purpose: base integer/boolean/type utility header for the freestanding boot environment. Key symbols: `u8/u16/u32/u64`, signed variants, `uint*_t` aliases for OPAL headers, `min/max`, `ARRAY_SIZE`, local `bool` definition. Dependencies: includes `<stdbool.h>` but then defines `typedef int bool`. Role: foundational types header for almost every file here. Risks/study: the explicit `bool` typedef after including `stdbool.h` is nonstandard but intentional in this environment.

## `sources/bpf-next/arch/powerpc/boot/ugecon.c`
Purpose: USB Gecko early-console support for GameCube/Wii. Key symbols: EXI register offsets, `ug_io_transaction()`, `ug_putc()`, `ug_console_write()`, `ug_probe()`, `ug_grab_exi_io_base()`. Dependencies: DT compatible lookup for `"nintendo,flipper-exi"`, MMIO, barrier, console hooks. Role: probes EXI slots for a USB Gecko adapter and, if found, provides a polled debug output path. Risks/study: only output is implemented; probing and transfers rely on strict EXI register semantics and slot offsets.

## `sources/bpf-next/arch/powerpc/boot/ugecon.h`
Purpose: declarations for USB Gecko support. Key symbols: `ug_probe()`, `ug_putc()`, `ug_console_write()`. Role: small public header for GameCube/Wii platform files. Risks/study: none.

## `sources/bpf-next/arch/powerpc/boot/util.S`
Purpose: miscellaneous low-level helpers, currently `udelay` and `timebase_period_ns`. Key symbols: global `timebase_period_ns` defaulting to 60 ns, `udelay` using `TBR` reads. Dependencies: timer SPR helpers/macros from `ppc_asm.h`. Role: software delay primitive used by serial editing, PCI reset timing, and other early boot waits. Risks/study: delay accuracy depends on `timebase_period_ns` being updated correctly by platform code.

## `sources/bpf-next/arch/powerpc/boot/wii-head.S`
Purpose: Wii entry head that sets up MMU/BATs/caches and turns on the front LED before entering common code. Key symbols: `_zimage_start`, BAT/HID0/HID4 programming, `_mmu_off/_mmu_on`. Dependencies: Wii/Broadway memory map and PowerPC BAT model. Role: low-level bootstrap normalization for Wii hardware, including MEM2 mapping. Risks/study: all mappings and the LED MMIO write are platform-specific.

## `sources/bpf-next/arch/powerpc/boot/wii.c`
Purpose: Wii platform init and MEM2 firmware carveout fixup. Key symbols: `mipc_infohdr`, `mipc_get_infohdr()`, `mipc_get_mem2_boundary()`, `platform_fixups()`, `EXI_CTRL_ENABLE`. Dependencies: embedded DT, EXI MMIO, USB Gecko probing, DT property editing. Role: initializes heap, enables EXI so USB Gecko probing works, optionally uses Gecko console, and shrinks the second `/memory/reg` range to keep the firmware-reserved MEM2 tail out of Linux RAM. Risks/study: relies on “mini” IPC metadata at fixed MEM2 addresses, with a fallback boundary if unavailable.

## `sources/bpf-next/arch/powerpc/boot/xz_config.h`
Purpose: XZ decompressor environment shim. Key symbols: `swab32p`, `get_le32`, `be32_to_cpup`, `get_unaligned_be32`, `put_unaligned_be32`, `memeq`, `memzero`, `DECOMPR_MM_H`, include of `include/linux/xz.h`. Dependencies: local types/swab helpers and endianness defines. Role: makes shared kernel XZ code compile in the pre-boot environment. Risks/study: compile-time endian branches must match the actual build target.

## `sources/bpf-next/arch/powerpc/boot/zImage.coff.lds.S`
Purpose: linker script for COFF/XCOFF-style zImage layout. Key symbols: `_start`, `_dtb_start/end`, `_vmlinux_start/end`, `_initrd_start/end`, `_end`. Dependencies: linker section names emitted by build pipeline. Role: orders text/data/embedded blobs for the COFF packaging path. Risks/study: sections like `.kernel:vmlinux.strip` are ABI between build tools and runtime code.

## `sources/bpf-next/arch/powerpc/boot/zImage.lds.S`
Purpose: primary linker script for bootwrapper images. Key symbols: output arch selection, dynamic sections, GOT/TOC handling for PPC64, embedded blob sections for DTB/vmlinux/initrd/ESM, `_start`/`_end` markers. Dependencies: `asm-generic/vmlinux.lds.h`, build config `CONFIG_PPC64_BOOT_WRAPPER`. Role: defines the runtime memory image consumed by boot code and host packaging tools. Risks/study: section ordering and alignment directly affect embedded payload discovery and relocations.

## `sources/bpf-next/arch/powerpc/boot/zImage.ps3.lds.S`
Purpose: PS3-specific linker script. Key traits: places raw kernel blob and DTB before wrapper text/data, defines GOT2 bounds, and aligns initrd/bss separately. Dependencies: PS3 boot path’s direct jump-to-zero assumptions. Role: matches the custom PS3 wrapper flow in `ps3.c` and reset overlay logic. Risks/study: layout differs materially from generic `zImage.lds.S`, so code sharing assumptions do not apply.

## `sources/bpf-next/arch/powerpc/crypto/Kconfig`
Purpose: Kconfig surface for powerpc crypto accelerators. Key symbols/config: `CRYPTO_AES_PPC_SPE`, `CRYPTO_AES_GCM_P10`, `CRYPTO_DEV_VMX`, `CRYPTO_DEV_VMX_ENCRYPT`, plus architecture dependencies (`SPE`, `PPC64`, `CPU_LITTLE_ENDIAN`, `VSX`). Dependencies: Crypto API symbols and CPU feature configs. Role: exposes build-time enablement and documents intended hardware/use cases. Risks/study: help text notes tradeoffs, especially the SPE AES implementation’s security/performance positioning.

## `sources/bpf-next/arch/powerpc/crypto/Makefile`
Purpose: kbuild wiring for powerpc crypto objects and assembly generation. Key symbols/config: object lists for SPE/P10/VMX, `flavour` selection by endianness/ELF ABI, Perl rules generating `aesp10-ppc.S` and `ghashp10-ppc.S`, `OBJECT_FILES_NON_STANDARD_*`. Dependencies: kbuild and Perl generator scripts. Role: build-system glue connecting Kconfig selections to final objects and generated assembly. Risks/study: generated assembly flavor depends on ABI/endian configuration.

## `sources/bpf-next/arch/powerpc/crypto/aes-gcm-p10-glue.c`
Purpose: Linux Crypto API glue for stitched AES-GCM on Power10+ little-endian PPC64. Key symbols: `p10_aes_gcm_ctx`, `gcm_ctx`, `Hash_ctx`, `vsx_begin/end`, `p10_aes_gcm_crypt()`, RFC4106 wrappers, `gcm_aes_algs[]`, `p10_init()/p10_exit()`. Dependencies: VSX enablement, Power10 assembly entry points (`aes_p10_*`, `gcm_*`), Crypto API scatterwalk/walk helpers, CPU feature detection. Role: manages key setup, AAD hashing, IV/tag handling, scatter-gather traversal, fallback registration through `simd_register_aeads_compat()`, and exports internal AEAD algorithms. Risks/study: careful SIMD/preemption handling is required; tag verification zeroes only the computed tag buffer on mismatch, and all logic assumes the assembly routines preserve the documented context layout offsets.

## `sources/bpf-next/arch/powerpc/crypto/aes-gcm-p10.S`
Purpose: Power10 stitched AES-GCM assembly core. Key symbols: `aes_p10_gcm_encrypt`, `aes_p10_gcm_decrypt`, `gcm_update`, numerous macros for saving VSRs, AES round batching, GHASH (`PPC_GHASH4x/1x`), partial-block handling, and `permx` data. Dependencies: PPC vector crypto instructions (`vcipher`, `vpmsumd`, etc.), context layouts from the glue code, endian/ABI conventions. Role: performs the hot path for 8-block and 1-block AES-CTR plus GHASH, including partial-block combination state kept in the GCM context. Risks/study: this is highly ABI-sensitive assembly; offsets like rounds at `240(6)` and partial length at `56(7)` must stay synchronized with C structs.

## `sources/bpf-next/arch/powerpc/crypto/aes-spe-glue.c`
Purpose: Crypto API glue for SPE-based AES ECB/CBC/CTR/XTS on e500-class PPC. Key symbols: `ppc_aes_ctx`, `ppc_xts_ctx`, `spe_begin/end`, setkey helpers, per-mode walkers, `aes_skcipher_algs[]`. Dependencies: external SPE assembly/key-expansion helpers, Crypto API skcipher/xts/gf128mul/scatterwalk APIs, preemption/SPE state management. Role: registers four skcipher algorithms and chunks work to bounded `MAX_BYTES` windows while SPE is enabled. Risks/study: no generic software fallback is used here; security/performance properties are described in Kconfig rather than enforced in code.

## `sources/bpf-next/arch/powerpc/crypto/aes_cbc.c`
Purpose: VMX/VSX-accelerated AES-CBC implementation for Power8 with fallback. Key symbols: `p8_aes_cbc_ctx`, init/exit/setkey, `p8_aes_cbc_crypt()`, exported `p8_aes_cbc_alg`. Dependencies: `aesp8-ppc.h` assembly helpers, Crypto API skcipher walk, `crypto_simd_usable()`, fallback `cbc(aes)` allocation. Role: provides high-priority accelerated CBC while deferring to fallback when SIMD use is unsafe. Risks/study: key setup reports `-EINVAL` for any assembly or fallback error, collapsing error detail.

## `sources/bpf-next/arch/powerpc/crypto/aes_ctr.c`
Purpose: VMX/VSX-accelerated AES-CTR for Power8 with fallback. Key symbols: `p8_aes_ctr_ctx`, `p8_aes_ctr_final()`, `p8_aes_ctr_crypt()`, `p8_aes_ctr_alg`. Dependencies: Power8 assembly helpers, skcipher walk, fallback `ctr(aes)`. Role: encrypts full blocks in batches with SIMD and handles a final partial block in C using one encrypted counter block. Risks/study: incrementing the IV after batch processing is manual and must stay aligned with the assembly helper’s block count behavior.

## `sources/bpf-next/arch/powerpc/crypto/aes_xts.c`
Purpose: VMX/VSX-accelerated AES-XTS for Power8 with fallback. Key symbols: `p8_aes_xts_ctx`, setkey validation through `xts_verify_key()`, `p8_aes_xts_crypt()`, `p8_aes_xts_alg`. Dependencies: tweak/encrypt/decrypt assembly helpers, skcipher walk, fallback `xts(aes)`. Role: installs accelerated XTS for aligned/full-block requests and falls back for non-SIMD or ciphertext-stealing cases. Risks/study: unlike the SPE XTS code, this file refuses non-block-multiple requests in the fast path and depends on fallback behavior for those edge cases.
