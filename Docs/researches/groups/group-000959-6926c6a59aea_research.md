## `sources/bpf-next/arch/xtensa/platforms/iss/simdisk.c`
- Purpose: simulator-only block driver exposing up to `MAX_SIMDISK_COUNT` RAMless disks backed by host files via `simc_*` calls; also exposes `/proc/simdisk/<n>` control files for attach/detach.
- Important symbols/config: `struct simdisk` holds filename, `spinlock_t`, `gendisk`, proc entry, user count, size, host fd. Module params `simdisk_count` and callback-based repeated `filename` inputs seed disks at init. Fixed major/minor policy is `SIMDISK_MAJOR 240`, `SIMDISK_MINORS 1`.
- Dependencies: Linux block layer (`blk_alloc_disk`, `add_disk`, `bio`, `block_device_operations`), procfs, uaccess helpers, and simulator ABI from `<platform/simcall.h>` (`simc_open/read/write/lseek/close`, `errno`).
- Integration role: `simdisk_submit_bio()` maps BIO segments and forwards sector I/O through `simdisk_transfer()`. `simdisk_attach()/detach()` manage host-file lifecycle and capacity. `module_init/exit` register the block major, allocate devices, and populate procfs.
- Risks/study notes: locking is coarse and held across host I/O; beyond-end I/O is only logged, not surfaced as BIO failure; `simc_lseek()` return values are not validated during transfers; init path ignores per-disk setup/attach failures and continues; procfs writes detach first, so failed reattach can leave a disk intentionally empty.

## `sources/bpf-next/arch/xtensa/platforms/xt2000/Makefile`
- Purpose: board-local build fragment for XT2000.
- Important symbols/config: `obj-y = setup.o` means only `setup.c` is always built for this platform.
- Dependencies/integration: plugs XT2000 platform setup into the arch build; no conditional devices defined here.
- Study note: all XT2000 platform behavior in this subset is concentrated in `setup.c` plus platform headers.

## `sources/bpf-next/arch/xtensa/platforms/xt2000/include/platform/hardware.h`
- Purpose: XT2000 board address/IRQ map.
- Important symbols/config: `SONIC83934_INTNUM`, `SONIC83934_ADDR`, synthetic PCI interrupt numbers `IRQ_PCI_A/B/C`, and `XT2000_LED_ADDR`.
- Dependencies: relies on Xtensa core interrupt numbering from `<asm/core.h>` and `IOADDR()` mapping.
- Integration role: consumed by XT2000 platform code/drivers to bind resources and LED MMIO.
- Risks/study notes: PCI IRQs are defined as Linux IRQ numbers above `XCHAL_NUM_INTERRUPTS`; code using them must understand the cascaded-controller convention.

## `sources/bpf-next/arch/xtensa/platforms/xt2000/include/platform/serial.h`
- Purpose: DUART constants for XT2000.
- Important symbols/config: interrupt lines `DUART16552_1_INTNUM`/`_2_INTNUM`, MMIO bases `DUART16552_1_ADDR`/`_2_ADDR`, crystal frequency `DUART16552_XTAL_FREQ`, and derived `BASE_BAUD`.
- Dependencies: Xtensa core IRQ macros plus `<asm/io.h>` MMIO addressing.
- Integration role: feeds `plat_serial8250_port` setup in `setup.c`.
- Study note: address order is channel 1 at `+0x20`, channel 2 at base; endianness adjustments happen in `setup.c`, not here.

## `sources/bpf-next/arch/xtensa/platforms/xt2000/setup.c`
- Purpose: XT2000 board bring-up, device registration, restart/poweroff handling, and LED heartbeat.
- Important symbols/config: `led_print()`, `xt2000_power_off()`, `xt2000_restart()`, timer-based `xt2000_heartbeat()`, `_SERIAL_PORT` macro, `xt2000_serial8250_device`, `xt2000_sonic_device`, and `xt2000_setup_devinit()` via `device_initcall`.
- Dependencies: platform headers for LED/UART/SONIC addresses, Linux platform bus, serial8250 core, timers, sys-off API, and `cpu_reset()`.
- Integration role: registers two 8250 UARTs and one `xtsonic` platform device; initializes visible board status through LEDs and installs platform restart/power-off hooks.
- Risks/study notes: device registration return values are ignored; LED writes assume MMIO side effects through raw stores; heartbeat uses a global timer with no teardown path visible here because the board setup is effectively permanent.

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/Makefile`
- Purpose: build rules for XTFPGA platform support.
- Important symbols/config: `setup.o` always built; `lcd.o` only when `CONFIG_XTFPGA_LCD` is enabled.
- Integration role: separates mandatory board setup from optional LCD support.
- Study note: LCD API is designed to compile out cleanly when the Kconfig option is disabled.

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/include/platform/hardware.h`
- Purpose: hardware map for XTAVNET/XTFPGA-family boards.
- Important symbols/config: IRQ assignment switches on `CONFIG_XTENSA_MX`; physical addresses for UART, FPGA registers, clock frequency register, DIP switches, software reset, OpenCores Ethernet region/buffer SRAM, and Cypress USB controller.
- Dependencies: Xtensa address constants like `XCHAL_KIO_PADDR` and `IOADDR()`.
- Integration role: central source for platform device resource tables and low-level MMIO accesses in `setup.c` and `lcd.c`.
- Risks/study notes: comments still refer to “XTAVNET”; consumers must distinguish physical vs virtual address macros carefully.

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/include/platform/lcd.h`
- Purpose: public LCD interface with config-dependent stubs.
- Important symbols/config: `lcd_disp_at_pos`, `lcd_shiftleft`, `lcd_shiftright`; when `CONFIG_XTFPGA_LCD` is off, these become empty inline functions.
- Integration role: lets board code call LCD helpers unconditionally.
- Study note: stubbed API keeps call sites simple and avoids ifdefs in consumers.

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/include/platform/serial.h`
- Purpose: board-specific serial clock definition.
- Important symbols/config: `BASE_BAUD` is read dynamically from `XTFPGA_CLKFRQ_VADDR / 16`.
- Dependencies: includes `platform/hardware.h`; expects clock register MMIO to be readable at runtime.
- Integration role: supports serial setup on variable-frequency FPGA bitstreams.
- Risk/study note: this macro dereferences MMIO directly, so repeated use implies repeated reads.

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/lcd.c`
- Purpose: low-level driver for the XTFPGA character LCD module.
- Important symbols/config: MMIO command/data addresses from `CONFIG_XTFPGA_LCD_BASE_ADDR`; init sequence constants like `LCD_DISPLAY_MODE8BIT`, `LCD_DISPLAY_MODE4BIT`, `LCD_CLEAR`; `lcd_put_byte()` handles 8-bit vs nibble access based on `CONFIG_XTFPGA_LCD_8BIT_ACCESS`.
- Dependencies: Linux delay helpers, `WRITE_ONCE`, board MMIO mapping, optional API header.
- Integration role: `arch_initcall(lcd_init)` initializes the display early and exports the simple text/shift helpers used by platform power-off paths.
- Risks/study notes: timings are hard-coded; function parameters use mutable `char *` though strings are often literals; direct MMIO writes assume the panel is already accessible and need no status polling.

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/setup.c`
- Purpose: XTFPGA board initialization, with separate OF and non-OF paths.
- Important symbols/config: restart/poweroff handlers, optional `platform_calibrate_ccount()`, `xtfpga_clk_setup()` registered via `CLK_OF_DECLARE`, `update_local_mac()` mutating DT property bytes from DIP switches, and fallback platform devices for `ethoc`, `c67x00`, and `serial8250`.
- Dependencies: sys-off API, OF/clock/provider APIs, platform resource/device APIs, LCD helpers, board MMIO registers, and in non-OF mode `ethoc`/`c67x00` platform data structures.
- Integration role: for DT systems it publishes a fixed-rate clock provider and patches the Ethernet node MAC; for non-DT systems it instantiates platform devices and populates runtime clock/MAC fields from FPGA registers.
- Risks/study notes: registration return values are mostly ignored; `update_local_mac()` overwrites only the last MAC byte; non-OF path assigns `hwaddr[5] = *(u32 *)DIP_SWITCHES_VADDR`, truncating to one byte by structure type; comments and identifiers still mix `xtfpga` and `xtavnet`.

## `sources/bpf-next/arch/xtensa/variants/csp/include/variant/core.h`
- Purpose: autogenerated Xtensa core capability header for the `csp` variant.
- Important symbols/config: defines ISA features (`XCHAL_HAVE_WINDOWED`, `XCHAL_HAVE_MAC16`, `XCHAL_HAVE_BOOLEANS`, no FP), cache geometry (`64B` lines, `64K I$`, `16K D$`), interrupts (`22` total, `16` external), vector addresses, MMU mode (`PTP MMU`, spanning way), and debug/TRAX support.
- Dependencies: consumed broadly by Xtensa arch code, low-level assembly, exception handling, and driver/platform headers.
- Integration role: this is ABI/tooling-critical metadata for code generation, register layout, interrupt mapping, cache ops, and vector placement.
- Risks/study notes: large macro surface means cross-variant comparisons matter; `XCHAL_HAVE_EXTERN_REGS=1` and `XCHAL_HAVE_BOOLEANS=1` align with extra save-state entries seen in its TIE headers.

## `sources/bpf-next/arch/xtensa/variants/csp/include/variant/tie-asm.h`
- Purpose: assembler save/restore macros for non-coprocessor optional/TIE state on `csp`.
- Important symbols/config: `xchal_ncp_store`/`xchal_ncp_load` cover `THREADPTR`, `ACCLO/ACCHI`, `BR`, `SCOMPARE1`, `M0..M3`; selection masks support option/TIE, compiler-use, and ABI categories; `XCHAL_NCP_NUM_ATMPS=1`.
- Dependencies: requires surrounding Xtensa HAL save-area macros (`xchal_sa_start`, `xchal_sa_align`) and assembler support for `rur/wur`, `rsr/wsr`.
- Integration role: part of context-switch, exception, or signal-save machinery that must preserve variant-specific architectural state.
- Study note: the macro ordering matches `tie.h` save-area metadata and reflects this variant’s boolean/threadptr/MAC16 features.

## `sources/bpf-next/arch/xtensa/variants/csp/include/variant/tie.h`
- Purpose: declarative description of optional/TIE save areas for `csp`.
- Important symbols/config: one coprocessor slot exists (`XTIOP` at CP7) but has zero save area; non-coprocessor save area is `36` bytes and lists 9 registers (`threadptr`, accumulators, `br`, `scompare1`, `m0..m3`); total optional-state save area is `48` bytes.
- Dependencies: paired with `tie-asm.h` and higher-level save-area tooling/debug metadata.
- Integration role: provides structured register metadata for save/restore codegen, debugging, and ABI-aware context preservation.
- Study note: `XCHAL_BYTE0_FORMAT_LENGTHS` includes full byte-length decoding table, relevant to disassembly/tooling.

## `sources/bpf-next/arch/xtensa/variants/dc232b/include/variant/core.h`
- Purpose: autogenerated core description for `dc232b`.
- Important symbols/config: smaller/older core profile than `csp`: max instruction size `3`, absolute literals enabled, no booleans, no external regs, `16K/16K` caches with `32B` lines, `22` interrupts and `17` external lines, `PTP MMU`.
- Integration role: constrains compiled code shape, interrupt routing, vector layout (`VECBASE` at `0xD0000000`), and runtime low-level facilities.
- Study note: no `XCHAL_HAVE_BOOLEANS` means no `BR` save-state entry in companion TIE metadata.

## `sources/bpf-next/arch/xtensa/variants/dc232b/include/variant/tie-asm.h`
- Purpose: assembler save/restore for `dc232b` optional state.
- Important symbols/config: stores `ACCLO/ACCHI`, `M0..M3`, `SCOMPARE1`, and `THREADPTR`; uses classic `rsr/wsr` syntax and needs `2` scratch temporaries.
- Dependencies: Xtensa HAL save-area macros plus special/user register access instructions.
- Integration role: preserves variant-specific MAC16 and thread pointer state during low-level context transitions.
- Study note: no boolean register handling, matching the core header.

## `sources/bpf-next/arch/xtensa/variants/dc232b/include/variant/tie.h`
- Purpose: save-area metadata for `dc232b`.
- Important symbols/config: one nominal coprocessor `XTIOP` with zero save area; NCP state is `32` bytes across 8 entries (`acclo`, `acchi`, `m0..m3`, `scompare1`, `threadptr`); total save area also `32`.
- Integration role: defines the exact serialized layout expected by `tie-asm.h`.
- Study note: register order differs slightly from some newer variants but contents are equivalent except for missing `br`.

## `sources/bpf-next/arch/xtensa/variants/dc233c/include/variant/core.h`
- Purpose: autogenerated core description for `dc233c`.
- Important symbols/config: similar lineage to `dc232b` but with `XCHAL_HAVE_EXTERN_REGS=1`, `XCHAL_HAVE_DFP=0` explicitly present, `PTP MMU` with spanning way, and `XCHAL_HAVE_IMEM_LOADSTORE=1`.
- Integration role: informs arch code about ISA, cache, interrupt, and vector behavior for this specific core revision (`LX4.0.1`).
- Study note: feature set is close to `dc232b`; key deltas are mostly capability macro expansions and MMU details.

## `sources/bpf-next/arch/xtensa/variants/dc233c/include/variant/tie-asm.h`
- Purpose: assembler save/restore macros for `dc233c` optional state.
- Important symbols/config: preserves `THREADPTR`, accumulators, `M0..M3`, and `SCOMPARE1`; supports `alloc` masking and uses one scratch temporary.
- Dependencies/integration: same HAL save-area framework as other modern autogenerated variants.
- Study note: layout groups the non-compiler-used caller-saved block (`M*` plus `SCOMPARE1`) into a contiguous 20-byte segment.

## `sources/bpf-next/arch/xtensa/variants/dc233c/include/variant/tie.h`
- Purpose: `dc233c` save-area metadata.
- Important symbols/config: one zero-sized `XTIOP` coprocessor slot; `32`-byte NCP state with 8 registers (`threadptr`, `acclo`, `acchi`, `m0..m3`, `scompare1`); total save area `32`.
- Integration role: authoritative register list for debugger/save-area tooling.
- Study note: no boolean register here either, despite otherwise modern header style.

## `sources/bpf-next/arch/xtensa/variants/de212/include/variant/core.h`
- Purpose: autogenerated core description for `de212`.
- Important symbols/config: no `THREADPTR`, no coprocessors, no booleans, identity-mapped non-PTP MMU-like protection (`XCHAL_HAVE_IDENTITY_MAP=1`, `XCHAL_HAVE_MIMIC_CACHEATTR=1`), internal IRAM/DRAM/XLMI regions defined, `8K/8K` caches, TRAX present.
- Integration role: materially different low-level environment from the other variants, especially memory map and lack of CP state.
- Risks/study notes: variant-specific RAM/XLMI address macros are ABI-relevant for linker scripts/startup; absence of `THREADPTR` and CP support simplifies context state but changes TLS expectations.

## `sources/bpf-next/arch/xtensa/variants/de212/include/variant/tie-asm.h`
- Purpose: assembler save/restore for `de212` optional non-CP state.
- Important symbols/config: only MAC16 accumulators plus `SCOMPARE1` and `M0..M3` are handled; no threadptr/boolean logic; one scratch temporary required.
- Integration role: context-preservation glue for a minimal optional-state set.
- Study note: ordering stores `SCOMPARE1` before `M0..M3`, which matches `tie.h` metadata.

## `sources/bpf-next/arch/xtensa/variants/de212/include/variant/tie.h`
- Purpose: save-area metadata for `de212`.
- Important symbols/config: no coprocessors at all; NCP save area is `28` bytes over 7 entries (`acclo`, `acchi`, `scompare1`, `m0..m3`); total rounded save area `32`.
- Integration role: defines the serialized optional-state footprint for low-level save/restore.
- Study note: this is the leanest save-state model in the provided set aside from `fsf`.

## `sources/bpf-next/arch/xtensa/variants/fsf/include/variant/core.h`
- Purpose: autogenerated core description for `fsf`.
- Important symbols/config: big-endian core, `64` address registers, no MAC16/booleans/coprocessors, write-through D-cache (`XCHAL_DCACHE_IS_WRITEBACK=0`), only `17` interrupts and `10` external lines, no NMI, simpler vector map.
- Integration role: defines a notably older/smaller Xtensa environment with different endian and interrupt properties.
- Risks/study notes: header guard is `_XTENSA_CORE_H` rather than `_XTENSA_CORE_CONFIGURATION_H`; big-endian and missing optional features are the main compatibility flags.

## `sources/bpf-next/arch/xtensa/variants/fsf/include/variant/tie-asm.h`
- Purpose: assembler save/restore macros for `fsf`.
- Important symbols/config: only `THREADPTR` is saved/restored; `XCHAL_NCP_NUM_ATMPS=1`.
- Integration role: optional architectural state is almost nonexistent, reflecting the core feature set.
- Study note: despite the core having `THREADPTR`, companion `tie.h` declares zero NCP save area, so this header is the noteworthy source of tension to verify elsewhere.

## `sources/bpf-next/arch/xtensa/variants/fsf/include/variant/tie.h`
- Purpose: optional/TIE save-area metadata for `fsf`.
- Important symbols/config: no coprocessors, `XCHAL_NCP_SA_SIZE=0`, `XCHAL_TOTAL_SA_SIZE=0`, and all save-area list macros empty.
- Integration role: tells tooling there is no preserved optional/TIE state.
- Risks/study notes: this conflicts with `tie-asm.h`, which does save `THREADPTR`; that mismatch is the main issue worth investigating if this variant is actively used.

## `sources/bpf-next/arch/xtensa/variants/test_kc705_be/include/variant/core.h`
- Purpose: autogenerated core description for a big-endian KC705 test configuration.
- Important symbols/config: big-endian LX6-class core with booleans, threadptr, MAC16, CP support, HiFi2/HiFi2EP enabled, prefetch support enabled, `16K/16K` caches, `22` interrupts, profiling interrupt, TRAX/perf counters.
- Integration role: this is the richest variant in the subset and drives both generic Xtensa behavior and AudioEngineLX coprocessor handling.
- Study note: `XCHAL_HAVE_HIFI2=1` and CP support directly explain the large CP1 save-area definitions in companion TIE headers.

## `sources/bpf-next/arch/xtensa/variants/test_kc705_be/include/variant/tie-asm.h`
- Purpose: assembler save/restore macros for both optional non-CP state and the `AudioEngineLX` coprocessor state.
- Important symbols/config: NCP macros preserve `THREADPTR`, accumulators, `BR`, `SCOMPARE1`, `M0..M3`. CP1 macros `xchal_cp1_store/load` save user regs `AE_*`, register files `aep0..7`, and `aeq0..3`; CP1 state requires `120` bytes and `8`-byte alignment.
- Dependencies: Xtensa HAL save-area framework plus AudioEngineLX-specific instructions (`ae_sp24x2s.i`, `ae_sq56s.i`, `ae_lp24x2.i`, `ae_lq56.i`).
- Integration role: critical for exception/context switching on cores with HiFi2/AudioEngineLX enabled.
- Risks/study notes: pointer arithmetic inside CP1 save/load macros is nontrivial and must stay consistent with `tie.h`; empty store/load macros are explicitly provided for other CP slots.

## `sources/bpf-next/arch/xtensa/variants/test_kc705_be/include/variant/tie.h`
- Purpose: structured save-area metadata for `test_kc705_be`, including AudioEngineLX coprocessor state.
- Important symbols/config: two coprocessors exist logically (`CP1 AudioEngineLX`, `CP7 XTIOP` with zero state); NCP save area is `36` bytes over 9 entries; CP1 save area is `120` bytes over 18 entries; total optional-state area is `160` bytes with `8`-byte alignment.
- Dependencies/integration: paired with the complex CP1 assembler macros and used by ABI/debug/save-area tooling.
- Study note: CP1 register list mixes user regs (`AE_*`) and register-file entries (`aep*`, `aeq*`), making this the most ABI-sensitive TIE description in the subset.
