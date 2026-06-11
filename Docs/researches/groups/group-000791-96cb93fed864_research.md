## `sources/bpf-next/arch/mips/kvm/vz.c`
Purpose: core KVM/MIPS VZ backend for hardware-assisted guest execution on MIPS, including guest CP0 virtualization, timer handling, guest-exit emulation, TLB/GuestID management, and KVM one-reg exposure.

Important symbols/configuration: `kvm_vz_callbacks` is the central vtable exported as `kvm_mips_callbacks`; per-CPU state is tracked in `last_vcpu[]`, `last_exec_vcpu[]`, and `kvm_vz_guest_vtlb_size`; Config register write filters are split into guest/user masks (`kvm_vz_config*_guest_wrmask`, `*_user_wrmask`); timer switching is handled by `kvm_vz_should_use_htimer`, `kvm_vz_acquire_htimer`, `kvm_vz_lose_htimer`, `kvm_vz_restore_timer`, `kvm_vz_save_timer`; guest exit decoders are `kvm_trap_vz_handle_gpsi/gsfc/hc/...`; register ABI is surfaced through `kvm_vz_num_regs`, `kvm_vz_copy_reg_indices`, `kvm_vz_get_one_reg`, `kvm_vz_set_one_reg`.

Dependencies/integration: tightly coupled to MIPS CP0 helpers/macros, KVM core (`struct kvm_vcpu`, `struct kvm_mips_callbacks`), VZ-only CPU feature flags (`cpu_has_vz`, `cpu_has_guestid`, `cpu_has_guestctl2`, EVA, MSA, FPU, Loongson options), guest TLB helpers, and KVM timer/MMIO emulation paths. It is effectively the architecture backend selected when VZ is present.

Risks: very stateful code with heavy reliance on precise CP0 ordering/hazards and preemption/IRQ disabling; timer hard/soft handoff has race-avoidance logic that is easy to regress; guest TLB sizing and GuestID versioning depend on per-CPU symmetry; several paths intentionally expose/deny config bits based on runtime feature detection; unsupported guest exits fall back to internal-error host exits.

Study notes: read in layers: callbacks table, guest-exit handlers, timer virtualization, GVA->GPA translation/EVA logic, one-reg ABI, then vcpu load/put/run and GuestID/TLB lifecycle. Loongson-specific branches materially change behavior.

## `sources/bpf-next/arch/mips/lantiq/Kconfig`
Purpose: top-level Kconfig for MIPS Lantiq SoCs, selecting SoC families, builtin DTB behavior, and PCI support.

Important symbols/configuration: `SOC_AMAZON_SE`, `SOC_XWAY`, `SOC_FALCON`; `SOC_TYPE_XWAY` is a hidden umbrella; builtin DT selection is via `LANTIQ_DT_NONE` and `DT_EASY50712`; `PCI_LANTIQ` is only available on `SOC_XWAY && PCI`.

Dependencies/integration: drives which subdirectories are built and which platform capabilities get selected (`PINCTRL_*`, `MFD_*`, `HAVE_PCI`, `BUILTIN_DTB`). The builtin-DTB choice directly supports old bootloaders not passing a DTB.

Risks: very little validation beyond Kconfig constraints; board support is narrow in this subset, especially builtin DT.

Study notes: this file defines the compilation matrix for the rest of `arch/mips/lantiq/*`.

## `sources/bpf-next/arch/mips/lantiq/Makefile`
Purpose: build wiring for common Lantiq arch code plus SoC-family subdirectories.

Important symbols/configuration: always builds `irq.o clk.o prom.o`; adds `early_printk.o` under `CONFIG_EARLY_PRINTK`; selects `xway/` or `falcon/` by SoC config.

Dependencies/integration: mirrors `Kconfig` choices and establishes common-vs-family code split.

Risks: none beyond normal build selection.

Study notes: useful as the map for where platform init lives.

## `sources/bpf-next/arch/mips/lantiq/clk.c`
Purpose: minimal Lantiq clock framework glue plus platform timer initialization.

Important symbols/configuration: static clock array `cpu_clk_generic[4]` stores CPU/FPI/IO/PPE rates; exported accessors are `clk_get_cpu/fpi/io/ppe`; generic rate/mux operations are thin wrappers on `struct clk`; `plat_time_init()` calls `ltq_soc_init()`, computes `mips_hpt_frequency` using `get_counter_resolution()` (`rdhwr $3`), and primes CP0 compare.

Dependencies/integration: depends on Lantiq-specific `struct clk` from local `clk.h`, on SoC init from `prom.h`, and on MIPS timekeeping globals. It is the bridge between SoC clock description and kernel timer calibration.

Risks: custom clock API is intentionally simple; `clk_enable`/`activate` return `-1` when unsupported rather than noop success; `get_counter_resolution()` assumes MIPS32r2 `rdhwr` availability.

Study notes: the interesting point is that timer frequency is derived from CPU clock divided by hardware counter resolution, not directly from raw CPU Hz.

## `sources/bpf-next/arch/mips/lantiq/clk.h`
Purpose: local clock definitions and SoC-specific frequency helper declarations.

Important symbols/configuration: many fixed frequency macros (`CLOCK_*`), custom `struct clk` with `clk_lookup`, rate table, module/bits metadata, and platform callbacks (`enable`, `activate`, `reboot`, etc.); declarations for `clkdev_add_static()` and xway-family rate calculators.

Dependencies/integration: shared by Lantiq common, Falcon, and XWAY code; provides the API used by drivers registering synthetic clock domains.

Risks: custom `struct clk` diverges from common clock framework expectations; users must understand which callbacks are meaningful.

Study notes: this header explains why the platform uses `clkdev_add` plus custom per-clock callbacks rather than CCF.

## `sources/bpf-next/arch/mips/lantiq/early_printk.c`
Purpose: early console output for Lantiq ASC UART before full driver init.

Important symbols/configuration: `prom_putchar()` spins on `LTQ_ASC_FSTAT` TX fullness and writes via `LTQ_ASC_TBUF`; endian-specific transmit buffer address handling is encoded with `#ifdef __BIG_ENDIAN`.

Dependencies/integration: relies on `LTQ_EARLY_ASC` and `ltq_r32/ltq_w8` MMIO helpers from SoC headers; used by generic early printk path.

Risks: busy-waiting with IRQs disabled; assumes early UART base is valid and clocked; no timeout.

Study notes: newline translation to CRLF is handled manually.

## `sources/bpf-next/arch/mips/lantiq/falcon/Makefile`
Purpose: Falcon SoC build list.

Important symbols/configuration: builds `prom.o reset.o sysctrl.o`.

Dependencies/integration: selected only under `CONFIG_SOC_FALCON`.

Risks: none.

Study notes: Falcon support is much smaller than XWAY in this subset.

## `sources/bpf-next/arch/mips/lantiq/falcon/prom.c`
Purpose: Falcon SoC identification and exception-vector setup.

Important symbols/configuration: `ltq_soc_detect()` reads `FALCON_CHIPID`, `FALCON_CHIPCONF`, `FALCON_CHIPTYPE`, fills `struct ltq_soc_info`, and sets `board_nmi_handler_setup` / `board_ejtag_handler_setup`; revision string is synthesized from `rev` and `srev`.

Dependencies/integration: depends on Falcon MMIO register defines from SoC headers and common Lantiq PROM types. It is called from common `prom_init()`.

Risks: unknown `partnum` is treated as unreachable; vector setup writes raw function pointers into boot registers, so address layout assumptions matter.

Study notes: part/type decoding distinguishes Falcon-D/V/M subvariants under a common compatible string.

## `sources/bpf-next/arch/mips/lantiq/falcon/reset.c`
Purpose: Falcon restart/halt/poweroff hooks.

Important symbols/configuration: `machine_restart()` writes boot password registers plus watchdog registers to trigger reboot; `ltq_boot_select()` is a dummy always returning `BS_SPI`; hooks are installed by `arch_initcall(mips_reboot_setup)`.

Dependencies/integration: integrates with MIPS reboot globals (`_machine_restart`, `_machine_halt`) and Lantiq MMIO helpers.

Risks: halt/poweroff are effectively infinite stop paths via `unreachable()` after IRQ disable; reboot logic is hardware-magic-heavy and not abstracted.

Study notes: this is bare-metal board control, not a generic restart framework.

## `sources/bpf-next/arch/mips/lantiq/falcon/sysctrl.c`
Purpose: Falcon system-control, clock-gate, and MMIO-core initialization.

Important symbols/configuration: sysctl/status register offsets and activation bits; `sysctl_activate/deactivate/clken/clkdis/reboot`; `falcon_gpe_enable()` programs GPE frequency from fuse/config state; `clkdev_add_sys()` allocates synthetic clocks with sysctl-backed callbacks; `ltq_soc_init()` maps DT-described core ranges, enables GPE, sets static CPU/FPI/IO rates, and registers many device clocks.

Dependencies/integration: depends on DT nodes (`lantiq,status-falcon`, `sys1-falcon`, etc.), common `clk.h`, and platform MMIO globals (`ltq_sys1_membase`, `ltq_ebu_membase`). It is the Falcon implementation behind common `ltq_soc_init()`.

Risks: panics if mandatory DT nodes/resources/remaps are missing; uses polling loops with large fixed retry counts; clock-device objects are heap-allocated and never freed.

Study notes: most device enablement is encoded as clock registration rather than direct driver-side PM hooks.

## `sources/bpf-next/arch/mips/lantiq/irq.c`
Purpose: interrupt-controller support for Lantiq ICU/EIU.

Important symbols/configuration: ICU register layout, optional EIU external IRQ block, `ltq_irq_type` / `ltq_eiu_type`, chained handler `ltq_hw_irq_handler()`, irqdomain mapping via `icu_of_init()`, and exported helpers `get_c0_perfcount_int()` / `get_c0_compare_int()`.

Dependencies/integration: depends on DT-compatible `lantiq,icu` and optional `lantiq,eiu-xway`; integrates with generic irqdomain/irqchip, MIPS CPU IRQ cascade, and EBU ack quirk handling.

Risks: silicon bug workaround assumes only highest set bit in `IOSR` is valid; affinity handling only updates software effective mask and real enabling picks the first CPU in that mask; optional EIU logic is XWAY-specific but lives in common file.

Study notes: pay attention to the distinction between MIPS CPU IRQ 2.. and internal ICU interrupt modules.

## `sources/bpf-next/arch/mips/lantiq/prom.c`
Purpose: common Lantiq early platform init, command-line parsing, DT handoff, and optional SMP override.

Important symbols/configuration: global `soc_info`, exported `ebu_lock`, `get_system_type()`, `ltq_soc_type()`, `prom_init_cmdline()`, `plat_mem_setup()`, and `prom_init()`. SMP special case replaces `vsmp_init_secondary()` behavior with `lantiq_init_secondary()` to enable interrupt mask bits.

Dependencies/integration: relies on SoC-specific `ltq_soc_detect()`, DT loader `get_fdt()/__dt_setup_arch()`, and MIPS firmware arguments `fw_arg0/fw_arg1`.

Risks: hard panic if no DTB is found; firmware argv parsing assumes KSEG1-accessible pointers; SMP override is conditional and narrow.

Study notes: this file is the generic entry path before family-specific `ltq_soc_init()` runs from `plat_time_init()`.

## `sources/bpf-next/arch/mips/lantiq/prom.h`
Purpose: shared Lantiq SoC descriptor and init declarations.

Important symbols/configuration: `struct ltq_soc_info` fields for name, revision, compatible string, type, and pretty `sys_type`; declarations for `ltq_soc_detect()` and `ltq_soc_init()`.

Dependencies/integration: consumed by common/family PROM and sysctrl code.

Risks: `name`/`compatible` are mutable pointers, not const.

Study notes: the SoC descriptor is the central handoff object between detection and generic platform code.

## `sources/bpf-next/arch/mips/lantiq/xway/Makefile`
Purpose: XWAY-family build list.

Important symbols/configuration: builds `prom.o sysctrl.o clk.o dma.o gptu.o dcdc.o vmmc.o`.

Dependencies/integration: selected by `CONFIG_SOC_TYPE_XWAY`.

Risks: none.

Study notes: XWAY support is broader and includes platform drivers for DMA, GPTU, DCDC, and VMMC.

## `sources/bpf-next/arch/mips/lantiq/xway/clk.c`
Purpose: XWAY-family clock-rate derivation from CGU registers.

Important symbols/configuration: helpers `ltq_danube_*`, `ltq_ar9_*`, `ltq_vr9_*`, `ltq_ar10_*`, `ltq_grx390_*`; `DDR_HZ` derived from `ram_clocks[]` and `CGU_SYS`; SoC-specific switch/case decoding translates register fields into fixed frequency constants.

Dependencies/integration: used by XWAY `sysctrl.c` to populate static CPU/FPI/PPE clocks.

Risks: frequency decoding is entirely table/bitfield based with little validation; unknown encodings often fall back to `0` or a default clock.

Study notes: this file is pure frequency policy; it does not program clocks.

## `sources/bpf-next/arch/mips/lantiq/xway/dcdc.c`
Purpose: lightweight platform driver exposing XRX200 DCDC core-voltage information.

Important symbols/configuration: `dcdc_probe()` maps the resource and logs `DCDC_BIAS_VREG1 * 8` mV; matched by `compatible = "lantiq,dcdc-xrx200"`; registered at `arch_initcall`.

Dependencies/integration: standard OF platform driver using Lantiq MMIO helpers only for register access macros.

Risks: global `dcdc_membase` implies single-instance assumption; read-only informational driver.

Study notes: there is no regulator framework integration here.

## `sources/bpf-next/arch/mips/lantiq/xway/dma.c`
Purpose: XWAY DMA engine setup and exported channel-management helpers.

Important symbols/configuration: low-level register helpers/macros; exported APIs `ltq_dma_enable_irq`, `disable_irq`, `ack_irq`, `open`, `close`, `alloc_tx`, `alloc_rx`, `free`, `init_port`; internal `ltq_dma_alloc()` allocates coherent descriptor rings and resets the channel; probe `ltq_dma_init()` powers/reset the engine, disables IRQs, resets all channels, and enables polling.

Dependencies/integration: depends on platform clock lookup, coherent DMA allocation, `struct ltq_dma_channel` / descriptor constants from `<xway_dma.h>`, and OF match `lantiq,dma-xway`.

Risks: spinlock-serialized global MMIO assumes one DMA block; busy wait on `DMA_CHAN_RST`; descriptor allocation failure is not checked in `ltq_dma_alloc()` before programming `CDBA`; channel count comes from hardware ID register.

Study notes: exported helpers are the platform ABI other XWAY drivers likely consume.

## `sources/bpf-next/arch/mips/lantiq/xway/gptu.c`
Purpose: GPTU timer block init plus clkdev wrappers that expose six timer channels as pseudo-clocks.

Important symbols/configuration: timer register layout macros; `gptu_enable/gptu_disable` request/free per-timer IRQs and start periodic counting; `clkdev_add_gptu()` registers six named clocks (`timer1a`..`timer3b`); `gptu_probe()` validates six IRQ resources, maps MMIO, enables block clock, checks `GPTU_MAGIC`, and registers clocks.

Dependencies/integration: platform driver matched on `lantiq,gptu-xway`; depends on local `struct clk` abstraction.

Risks: IRQ resource count is hard-coded to 6; driver name variable is misleading (`dma_driver` for GPTU); timers are controlled via clock enable/disable semantics, which is unusual.

Study notes: this is a platform service layer, not a generic Linux timer driver.

## `sources/bpf-next/arch/mips/lantiq/xway/prom.c`
Purpose: XWAY-family SoC identification.

Important symbols/configuration: `ltq_soc_detect()` reads `LTQ_MPS_CHIPID`, maps part IDs to names/types/compatible strings across Danube/Twinpass/Amazon_SE/AR9/VR9/AR10/GRX390 families, and formats revision as `"1.%d"`.

Dependencies/integration: called by common `prom_init()`; depends on many SoC ID constants from `lantiq_soc.h`.

Risks: unknown IDs are `unreachable()`; Amazon_SE explicitly panics if built with PCI enabled.

Study notes: this is the source of `of_machine_is_compatible()` expectations used later in XWAY sysctrl code.

## `sources/bpf-next/arch/mips/lantiq/xway/sysctrl.c`
Purpose: XWAY-family core MMIO mapping, PMU/CGU clock control, and large clock registration table.

Important symbols/configuration: PMU register models for legacy and AR10/GRX390 variants; helpers `ltq_pmu_enable/disable`, `cgu_enable/disable`, `pmu_enable/disable`, `usb_set_clock`, `pci_enable`, `pci_ext_enable`, `clkout_enable`; clock registration helpers `clkdev_add_pmu`, `clkdev_add_cgu`, `clkdev_add_pci`, `clkdev_add_clkout`; `ltq_soc_init()` maps PMU/CGU/EBU from DT, unprotects flash EBU buscon, registers generic and SoC-specific clocks, and sets static rates by runtime compatible matching.

Dependencies/integration: central XWAY platform bring-up file; depends on DT nodes, `clk.h` frequency helpers, and many device path strings used as `clkdev` keys.

Risks: large amount of board policy encoded in string-matched compat checks and hard-coded device names; panics if core DT nodes/resources/remaps are missing; PMU polling loops can hang/panic on hardware mismatch.

Study notes: this file is the best map of which peripherals exist on which XWAY-derived SoCs and how they are power-gated.

## `sources/bpf-next/arch/mips/lantiq/xway/vmmc.c`
Purpose: reserve a coherent 1 MiB CP1 memory area and optionally drive relay GPIOs for VMMC.

Important symbols/configuration: global `cp1_base`; exported `ltq_get_cp1_base()` panics if probe has not run; `vmmc_probe()` allocates coherent memory, stores `CPHYSADDR()` as the base, then requests all GPIOs on the device as output-high and labels them `"vmmc-relay"`.

Dependencies/integration: built as a builtin platform driver on `compatible = "lantiq,vmmc-xway"`.

Risks: no check for failed `dma_alloc_coherent()` before `CPHYSADDR`; global singleton design; coherent virtual address is converted to physical-looking pointer, so callers must know this ABI.

Study notes: this is clearly platform-specific service code for telephony/voice firmware memory.

## `sources/bpf-next/arch/mips/lib/Makefile`
Purpose: build list for MIPS arch-specific low-level library routines.

Important symbols/configuration: `lib-y` contains bitops/checksum/delay/memory/uaccess/uncached helpers; optional objects gated by `CONFIG_PCI`, `CONFIG_GENERIC_CSUM`, `CONFIG_CPU_GENERIC_DUMP_TLB`, `CONFIG_CPU_R3000`; also builds libgcc-style support objects.

Dependencies/integration: defines which optimized assembly/C implementations replace or augment generic kernel helpers.

Risks: none directly; this file determines ABI-support objects such as `__bswap*` and `__multi3`.

Study notes: use this as the index for low-level runtime support.

## `sources/bpf-next/arch/mips/lib/bitops.c`
Purpose: fallback MIPS atomic-ish bit operations implemented by local IRQ masking.

Important symbols/configuration: `__mips_set_bit`, `__mips_clear_bit`, `__mips_change_bit`, and `__mips_test_and_*` variants; `__mips_xor_is_negative_byte()` returns previous sign bit of byte 0x80 after XOR.

Dependencies/integration: exported symbols back generic bitops when no LL/SC or better primitive is available.

Risks: atomicity is only local-CPU via `raw_local_irq_save`; not SMP-safe against concurrent memory access from other CPUs without stronger guarantees elsewhere.

Study notes: these are fallback primitives, not the preferred fast path.

## `sources/bpf-next/arch/mips/lib/bswapdi.c`
Purpose: libgcc-style 64-bit byte-swap helper.

Important symbols/configuration: `__bswapdi2()` returns `___constant_swab64(u)` and is exported.

Dependencies/integration: satisfies compiler-generated helper calls.

Risks: none.

Study notes: tiny ABI-support file.

## `sources/bpf-next/arch/mips/lib/bswapsi.c`
Purpose: libgcc-style 32-bit byte-swap helper.

Important symbols/configuration: `__bswapsi2()` returns `___constant_swab32(u)` and is exported.

Dependencies/integration: compiler helper support.

Risks: none.

Study notes: tiny ABI-support file.

## `sources/bpf-next/arch/mips/lib/csum_partial.S`
Purpose: optimized assembly for Internet checksum and checksum+copy routines, including EVA-aware user access.

Important symbols/configuration: `csum_partial`; macro-heavy alignment and chunking logic (`CSUM_BIGCHUNK*`, `ADDC*`); shared checksum/copy generator `__BUILD_CSUM_PARTIAL_COPY_USER`; exported symbols include `__csum_partial_copy_nocheck` and EVA/non-EVA user-copy variants.

Dependencies/integration: depends on MIPS ABI width (`USE_DOUBLE`), endianness, EVA support, exception-table fixups, and uaccess conventions.

Risks: highly architecture-specific and exception-sensitive; correctness depends on subtle alignment/odd-buffer handling and exception recovery. EVA and legacy paths differ materially.

Study notes: treat as two subsystems: pure checksum path first, then copy+checksum path with exception-table macros.

## `sources/bpf-next/arch/mips/lib/delay.c`
Purpose: generic MIPS busy-wait delay primitives when platform-specific delay is absent.

Important symbols/configuration: `__delay`, `__udelay`, `__ndelay`; `__delay` is a tight decrement loop in asm; micro/nano delay convert time units using `raw_current_cpu_data.udelay_val`, `HZ`, and fixed multipliers.

Dependencies/integration: compiled only when `!CONFIG_HAVE_PLAT_DELAY`; provides kernel standard delay symbols.

Risks: timing quality depends on calibrated `udelay_val`; only appropriate for short delays.

Study notes: the comments explain the multiplier-based division avoidance.

## `sources/bpf-next/arch/mips/lib/dump_tlb.c`
Purpose: debug dump of R4x00-style TLB contents and relevant registers.

Important symbols/configuration: `dump_tlb_regs()`, `dump_tlb_all()`, internal `dump_tlb()`, helper `msk2str()`. Handles guestid, MMID, XPA, RI/XI, HTW fields, and skips invalid/unused entries.

Dependencies/integration: depends on rich CPU feature flags and direct CP0/TLB operations; used for diagnostics only.

Risks: invasive low-level register walking; must restore saved TLB-related registers on exit.

Study notes: useful for understanding MIPS TLB encoding, especially guestid/xpa handling.

## `sources/bpf-next/arch/mips/lib/iomap-pci.c`
Purpose: legacy PCI iomap helpers for MIPS.

Important symbols/configuration: `__pci_ioport_map()` derives a port-mapped I/O cookie from `pci_controller->io_map_base`, warning and patching up if unset; `pci_iounmap()` only calls `iounmap()` for addresses outside the controller’s I/O window.

Dependencies/integration: only built under `CONFIG_PCI_DRIVERS_LEGACY`; ties Linux PCI APIs to MIPS host-controller bookkeeping.

Risks: continuing with missing `io_map_base` is explicitly a stopgap; multi-domain PCI panics to avoid corruption.

Study notes: the subtlety is that not every `pci_iounmap()` should unmap.

## `sources/bpf-next/arch/mips/lib/iomap_copy.c`
Purpose: MMIO-to-memory block copy in 64-bit units.

Important symbols/configuration: `__ioread64_copy()` reads raw 64-bit quantities on 64-bit builds, otherwise delegates to `__ioread32_copy()` with doubled count.

Dependencies/integration: exported generic helper used by IO subsystems.

Risks: no ordering guarantee or trailing barrier, as documented.

Study notes: intentionally minimal wrapper.

## `sources/bpf-next/arch/mips/lib/libgcc.h`
Purpose: local type/layout definitions for libgcc-style multiword helpers.

Important symbols/configuration: `word_type`, endian-dependent `DWstruct`/`TWstruct`, unions `DWunion` and `TWunion`, and `ti_type` for 128-bit arithmetic on 64-bit MIPSr6.

Dependencies/integration: consumed by helpers like `multi3.c`.

Risks: structure layout is endian-sensitive by design.

Study notes: this header exists to model split high/low halves in compiler helper implementations.

## `sources/bpf-next/arch/mips/lib/memcpy.S`
Purpose: optimized assembly for `memcpy`, `memmove`, reverse copy, and raw user-copy backends, including EVA support and exception recovery.

Important symbols/configuration: macro generator `__BUILD_COPY_USER`; exported `memcpy`, `memmove`, `__rmemcpy`, `__raw_copy_from_user`, `__raw_copy_to_user`; alignment-specific fast paths, optional prefetching, LR-based unaligned handling, and extensive exception-table fixups.

Dependencies/integration: depends on CPU width, endianness, EVA, prefetch capability, and uaccess thread bookkeeping (`THREAD_BUADDR`) for precise fault recovery.

Risks: one of the most fragile files in the subset; user-copy semantics depend on exact maintenance of `src`, `dst`, and `AT`; many build-time CPU options materially change code shape.

Study notes: read comments around “Spec” and exception handler invariants first; they explain the whole design.

## `sources/bpf-next/arch/mips/lib/memset.S`
Purpose: optimized assembly for `memset` and zeroing helpers with EVA-aware exception handling.

Important symbols/configuration: macro `__BUILD_BZERO`; exported `memset` and `__bzero`; alignment handling via partial left/right stores or byte fallback; large-block fill via repeated `f_fill64`; exception fixups compute remaining bytes for user-facing zeroing helpers.

Dependencies/integration: depends on word size, micromips quirks, EVA support, and exception-table plumbing.

Risks: fixup math is subtle; code shape changes under `CONFIG_CPU_NO_LOAD_STORE_LR` and `CONFIG_CPU_MICROMIPS`.

Study notes: unlike generic memset, this assembly also serves fault-tolerant zeroing semantics.

## `sources/bpf-next/arch/mips/lib/mips-atomic.c`
Purpose: fallback interrupt-disable implementations for local IRQ save/restore on CPUs lacking `di/ei`.

Important symbols/configuration: `arch_local_irq_disable`, `arch_local_irq_save`, `arch_local_irq_restore`; inline asm manipulates CP0 status and uses `__irq_disable_hazard`.

Dependencies/integration: built only when `!CONFIG_CPU_HAS_DIEI`; exported as architecture IRQ primitives.

Risks: correctness depends on exact hazard sequencing and preemption suppression; comments note TX49 errata sensitivity.

Study notes: this file explains why simple status writes are not sufficient on older MIPS cores.

## `sources/bpf-next/arch/mips/lib/multi3.c`
Purpose: provide `__multi3` 128-bit multiply helper only for a narrow compiler/CPU combination.

Important symbols/configuration: compiled only on `CONFIG_64BIT && CONFIG_CPU_MIPSR6 && GCC < 10`; uses `dmulu`/`dmuhu` to compute low 128 bits from split high/low halves in `TWunion`.

Dependencies/integration: fixes old GCC suboptimal intrinsic emission for mips64r6.

Risks: absent outside that narrow config window by design.

Study notes: this is a targeted ABI workaround, not a general arithmetic library.

## `sources/bpf-next/arch/mips/lib/r3k_dump_tlb.c`
Purpose: debug dump of R3000-style TLB contents.

Important symbols/configuration: `dump_tlb_regs()`, `dump_tlb_all()`, internal `dump_tlb()` using old `tlbr` path and R3K-specific entry bits.

Dependencies/integration: built for `CONFIG_CPU_R3000`; much simpler than the R4x00 dump path.

Risks: prints only live entries by matching ASID/global bits and skipping KSEG0-marked empties.

Study notes: contrasts nicely with the richer modern `dump_tlb.c`.

## `sources/bpf-next/arch/mips/lib/strncpy_user.S`
Purpose: assembly backend for copying a NUL-terminated string from user memory into kernel memory with fault detection.

Important symbols/configuration: `__strncpy_from_user_asm`; loops bytewise until NUL, length limit, or exception; returns `-EFAULT` on early fault, otherwise copied length.

Dependencies/integration: uses exception table and EVA `lbue` when configured.

Risks: intentionally does not handle user pointers that wrap into kernel space cleanly; bytewise implementation favors simplicity over throughput.

Study notes: return semantics are documented in the comment and matter for callers.

## `sources/bpf-next/arch/mips/lib/strnlen_user.S`
Purpose: assembly backend to measure user string length up to a limit, including terminating NUL.

Important symbols/configuration: `__strnlen_user_asm`; returns size including NUL, or `0` on fault.

Dependencies/integration: uses exception-table loads and optional EVA access.

Risks: comment explicitly accepts a small overread risk into early KSEG0 for performance.

Study notes: unlike `strncpy_user`, this returns `0` on fault rather than `-EFAULT`.

## `sources/bpf-next/arch/mips/lib/uncached.c`
Purpose: run a function via an uncached alias of its code and stack.

Important symbols/configuration: `run_uncached(void *func)` remaps the current stack pointer and function pointer into CKSEG1 or XKPHYS uncached space, then `jalr`s through the uncached alias.

Dependencies/integration: depends on MIPS segment-address rules and cache alias macros.

Risks: only supports specific cached-origin address ranges; anything else is `BUG()`. Assumes simple call/return ABI without complex stack argument sharing.

Study notes: useful for hardware operations that must not observe cached instruction/data behavior.

## `sources/bpf-next/arch/mips/loongson2ef/Kconfig`
Purpose: Kconfig for Loongson2EF machines and CS5536 options.

Important symbols/configuration: machine choice between `LEMOTE_FULOONG2E` and `LEMOTE_MACH2F`; both select large bundles of Loongson-specific arch capabilities; optional `CS5536_MFGPT` timer depends on `CS5536 && !HIGH_RES_TIMERS`; helper bools `CS5536`, `LOONGSON_UART_BASE`, `LOONGSON_MC146818`.

Dependencies/integration: drives compilation of `common/`, board dirs, and whether CS5536 timer virtualization is used instead of generic R4K timer paths.

Risks: `CS5536_MFGPT` explicitly conflicts with high-resolution timers and is required for correct CPUFreq timing on these systems per help text.

Study notes: this is the policy switchboard for the Loongson subset here.

## `sources/bpf-next/arch/mips/loongson2ef/Makefile`
Purpose: build wiring for Loongson2EF common code and board families.

Important symbols/configuration: always adds `common/` under `CONFIG_MACH_LOONGSON2EF`; board-specific subdirs selected by `CONFIG_LEMOTE_FULOONG2E` and `CONFIG_LEMOTE_MACH2F`.

Dependencies/integration: mirrors the Kconfig machine choice.

Risks: none.

Study notes: the real platform logic in this subset is in `common/`.

## `sources/bpf-next/arch/mips/loongson2ef/common/Makefile`
Purpose: build list for common Loongson2EF support.

Important symbols/configuration: core objects include setup/init/env/time/reset/irq/bonito-irq/mem/machtype/platform, optional `pci.o`, serial support, RTC, CS5536 subdir, and suspend support.

Dependencies/integration: determines which common services are available based on config flags like `CONFIG_PCI`, `CONFIG_CS5536`, `CONFIG_SUSPEND`.

Risks: none directly.

Study notes: useful for identifying which functionality likely lives outside this prompt subset.

## `sources/bpf-next/arch/mips/loongson2ef/common/bonito-irq.c`
Purpose: Bonito/Loongson interrupt chip setup for 32 board-level IRQs.

Important symbols/configuration: simple `bonito_irq_enable/disable`, `bonito_irq_type`, and `bonito_irq_init()` assigning `handle_level_irq`; Loongson2E additionally reserves IRQ 10 for `"dma_timeout"` via `request_irq(no_action)`.

Dependencies/integration: depends on Loongson MMIO globals/macros like `LOONGSON_INTENSET/CLR`.

Risks: very thin chip driver; DMA-timeout IRQ reservation is platform-specific and easy to miss.

Study notes: this is a straightforward mask/unmask controller, not a full domain-based irqchip.

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/Makefile`
Purpose: build list for CS5536 virtual support modules and optional MFGPT timer.

Important symbols/configuration: always builds PCI/IDE/ACC/OHCI/ISA/EHCI VSM objects under `CONFIG_CS5536`; adds `cs5536_mfgpt.o` under `CONFIG_CS5536_MFGPT`.

Dependencies/integration: these files emulate PCI config-space views for southbridge functions.

Risks: none.

Study notes: “Virtual Support Module” is the organizing concept for the following files.

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_acc.c`
Purpose: VSM for CS5536 ACC PCI function config-space emulation.

Important symbols/configuration: `pci_acc_write_reg()` and `pci_acc_read_reg()` translate PCI config writes/reads into MSR operations for command/status/BAR/interrupt setup; BAR probing uses `SOFT_BAR_ACC_FLAG`.

Dependencies/integration: depends on CS5536 MSR access helpers and config-space constants from `cs5536_pci.h`; likely called from a central CS5536 PCI emulation layer not shown here.

Risks: behavior is very register-magic-driven; only selected config registers are implemented, others silently ignore/read zero.

Study notes: common pattern across CS5536 VSM files is BAR-size probe via soft flags plus MSR-backed config emulation.

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_ehci.c`
Purpose: VSM for CS5536 EHCI PCI function config-space emulation.

Important symbols/configuration: `pci_ehci_write_reg()` programs command bits, BAR0 mapping, legacy SMI enable, and frame-length adjustment through USB/GLIU/GLCP MSRs; `pci_ehci_read_reg()` synthesizes standard config-space fields.

Dependencies/integration: same VSM framework as other CS5536 functions.

Risks: BAR0 handling assumes memory BAR semantics only; unsupported registers default to zero/no-op.

Study notes: compare with ACC/IDE to see the shared config emulation pattern.

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_ide.c`
Purpose: VSM for CS5536 IDE PCI function config-space emulation.

Important symbols/configuration: `pci_ide_write_reg()` handles command/status/cacheline, BAR4, and several IDE-specific tuning/power registers; `pci_ide_read_reg()` synthesizes matching config-space state from MSRs.

Dependencies/integration: uses IDE-, GLIU-, SB-, and GLCP-related MSRs.

Risks: only BAR4 is implemented as active BAR; write paths silently ignore many standard header fields.

Study notes: this file exposes more device-specific config than ACC/EHCI.

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_isa.c`
Purpose: VSM for CS5536 ISA bridge PCI function config-space emulation plus a PCI quirk.

Important symbols/configuration: BAR handling is generalized via `divil_msr_reg[]`, `soft_bar_flag[]`, `sb_msr_reg[]`; `divil_lbar_enable/disable`, `pci_isa_write_bar`, `pci_isa_read_bar`, `pci_isa_write_reg`, `pci_isa_read_reg`; PCI fixup `cs5536_isa_mmio_always_on()` forces `dev->mmio_always_on = 1`.

Dependencies/integration: depends on CS5536 DIVIL/SB/GLCP MSRs and Linux PCI quirk infrastructure.

Risks: comment explains a real race: disabling southbridge MMIO during config can deadlock timer IRQ acknowledgment, so `mmio_always_on` is critical when MFGPT is in use.

Study notes: this is the richest CS5536 VSM file because the ISA bridge fronts many low-level blocks.

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_mfgpt.c`
Purpose: clockevent/clocksource support for the CS5536 MFGPT timer.

Important symbols/configuration: exported `disable_mfgpt0_counter()` / `enable_mfgpt0_counter()`; periodic clockevent via `mfgpt_clockevent`; interrupt handler `timer_interrupt()` acks comparator 2 and fires the event handler; `setup_mfgpt0_timer()` wires interrupt routing MSRs and registers the clockevent; `mfgpt_read()` composes a monotonic-ish clocksource from `jiffies * COMPARE + counter`; `init_mfgpt_clocksource()` only registers on UP systems.

Dependencies/integration: depends on CS5536 MMIO/MSRs, Linux clockevents/clocksource, and MIPS time init.

Risks: oneshot mode is intentionally unsupported due to high deviation; clocksource is disabled on SMP because MFGPT “does not scale”; `mfgpt_read()` relies on static `old_count/old_jifs` and spinlocking to smooth underflow races.

Study notes: this file is both hardware timer driver and workaround layer for a timer that overflows every tick.
