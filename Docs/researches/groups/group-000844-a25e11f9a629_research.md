## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/switch.c`
Purpose: host-side SPU context save/restore engine for Cell SPUs, implementing the Book IV sequence across PPE-managed MMIO, DMA, interrupt masking, and SPU-side helper programs (`spu_save_code`, `spu_restore_code`).

Important symbols/configuration: the file is structured as stepwise helpers for save/restore (`save_*`, `restore_*`, `harvest()`, `quiece_spu()`, `__do_spu_save()`, `__do_spu_restore()`), with polling macros `POLL_WHILE_TRUE/FALSE`, exported entry points `spu_save()` and `spu_restore()`, and CSA initializers `spu_init_csa()/spu_fini_csa()`. State is split across `struct spu_state` subregions (`prob`, `priv1`, `priv2`, `lscsa`) and mirrored through MMIO register helpers from `asm/spu*.h`.

Dependencies: heavy dependence on SPU register layouts and helper accessors (`spu_int_mask_*`, `spu_mfc_sr1_*`, `spu_tlb_invalidate`, `spu_setup_kernel_slbs`, `spu_cpu_affinity_set`), endian MMIO (`in_be32/64`, `out_be32/64`), Linux IRQ synchronization, and embedded SPU save/restore blobs from included headers.

Integration role: this is the core low-level context-switch substrate behind `spufs`, bridging Linux task/context management to actual SPU hardware state. `spu_save()` can panic on unexpected failures; `spu_restore()` always performs `harvest()` first to normalize hardware before replaying saved state.

Risks: several steps are intentionally stubbed (`acquire_spu_lock`, user mapping inhibit/restore, watchdogs, some pending-interrupt handling), so correctness depends on external serialization and incomplete spec coverage. Poll loops can sleep via `yield()`, which is unusual in low-level sequencing. `spu_save()` discards nonfatal return codes 2/6 by always returning 0 after possible panic, so callers only get success/fatal behavior. Hardware sequencing is brittle: ordering barriers (`eieio`, `mb`, `iobarrier_*`) and exact channel/register reset values matter.

Study notes: read it as three phases per direction: quiesce/reset, CSA register snapshot/replay, LSCSA/SPU-assisted memory/register transfer. Track how `csa->priv2.mfc_control_RW` is mutated to preserve DMA queue/decrementer semantics, and how `lscsa->stopped_status` encodes post-restore stop-state reconstruction instead of patching SPU restore code.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/syscalls.c`
Purpose: implements the `spufs` syscall callbacks for creating an SPU context file and running an SPU from user space.

Important symbols/configuration: `do_spu_run()` validates the file against `spufs_context_fops`, copies in/out `npc` and `status`, and delegates to `spufs_run_spu()`. `do_spu_create()` uses VFS path creation helpers and calls `spufs_create()`. These are published through global `struct spufs_calls spufs_calls`.

Dependencies: `spufs.h`, VFS/mount/namei helpers, `uaccess`, and optional coredump hooks under `CONFIG_COREDUMP`.

Integration role: this is the narrow syscall-to-filesystem bridge that lets generic kernel syscall plumbing call into `spufs` operations.

Risks: thin wrapper only; main correctness hinges on downstream `spufs_*` helpers. `do_spu_run()` does partial result propagation even if later `put_user()` fails.

Study notes: useful as the entry layer when tracing user-visible SPU lifecycle: create via `spu_create`, then run via `spu_run`, with `struct spufs_calls` serving as the ABI handoff point.

## `sources/bpf-next/arch/powerpc/platforms/chrp/Kconfig`
Purpose: platform selection for 32-bit CHRP machines.

Important symbols/configuration: `CONFIG_PPC_CHRP` depends on `PPC_BOOK3S_32`, defaults `y`, and selects RTAS, MPIC, i8259, indirect PCI, MPC106 support, 16550 udbg, hash MMU, and forced PCI.

Dependencies: Kconfig symbols only.

Integration role: pulls in the CHRP platform code and required subsystems for boot, interrupt routing, firmware calls, and PCI.

Risks: broad `default y` and many `select`s mean enabling CHRP implicitly drags in a specific firmware/interrupt/PCI model.

Study notes: the selected symbols explain later code assumptions: RTAS availability, OpenPIC/i8259 coexistence, and classic 32-bit hash MMU.

## `sources/bpf-next/arch/powerpc/platforms/chrp/Makefile`
Purpose: build composition for CHRP platform objects.

Important symbols/configuration: always builds `setup.o time.o pegasos_eth.o pci.o`; conditionally adds `smp.o` and `nvram.o`.

Dependencies: `CONFIG_SMP`, `CONFIG_NVRAM`.

Integration role: shows the platform baseline versus optional SMP/NVRAM support.

Risks: `pegasos_eth.o` is always linked for CHRP even though only some machines use it; runtime checks must keep it inert.

Study notes: good map for which files matter at boot versus machine-specific sidecars.

## `sources/bpf-next/arch/powerpc/platforms/chrp/chrp.h`
Purpose: small declaration header for CHRP platform-local helpers.

Important symbols/configuration: RTC/NVRAM init APIs and `chrp_find_bridges()`.

Dependencies: implicit `struct rtc_time` declarations from included consumers.

Integration role: ties `setup.c`, `time.c`, `nvram.c`, and `pci.c` together without exporting more than needed.

Risks: minimal; header only.

Study notes: use it to identify the platform init surface.

## `sources/bpf-next/arch/powerpc/platforms/chrp/gg2.h`
Purpose: register and memory-map definitions for the Golden Gate II chipset used on LongTrail-class CHRP systems.

Important symbols/configuration: fixed physical windows (`GG2_PCI_MEM_BASE`, `GG2_PCI_CONFIG_BASE`, etc.), per-register offsets for bridge/DRAM/cache/error control, and external `gg2_pci_config_base`.

Dependencies: none beyond I/O mapping consumers.

Integration role: supports LongTrail-specific PCI config access and CPU info reporting in `pci.c`/`setup.c`.

Risks: hard-coded chipset layout; misuse of offsets or endian assumptions would corrupt bridge state.

Study notes: this header is pure hardware ABI; later code uses it for PCI config space access and board introspection.

## `sources/bpf-next/arch/powerpc/platforms/chrp/nvram.c`
Purpose: CHRP NVRAM backend using RTAS fetch/store services and device-tree sizing.

Important symbols/configuration: global `nvram_size`, 1-byte staging buffer `nvram_buf[4]`, lock `nvram_lock`, read/write helpers bound into `ppc_md`, and `chrp_nvram_init()` which discovers `/nvram` and `#bytes`.

Dependencies: RTAS calls/tokens, OF tree, `ppc_md` machine descriptor hooks.

Integration role: installs platform NVRAM operations used by generic PPC NVRAM consumers.

Risks: single-byte RTAS transactions only; if firmware expects stronger alignment/size rules, behavior depends on RTAS. Uses `__pa(nvram_buf)` on static kernel memory, so assumptions about physical accessibility matter.

Study notes: a good example of CHRP deferring persistent storage access entirely to firmware rather than direct MMIO.

## `sources/bpf-next/arch/powerpc/platforms/chrp/pci.c`
Purpose: CHRP PCI host bridge discovery and per-machine PCI config-space access/fixups.

Important symbols/configuration: two `pci_ops` implementations (`gg2_pci_ops` for LongTrail VLSI GG2, `rtas_pci_ops` for firmware-mediated config), helper setups for Python, Pegasos2, and generic bridge enumeration in `chrp_find_bridges()`. Also includes device fixups for Winbond ATA and VIA IDE quirks.

Dependencies: OF tree, RTAS, indirect PCI helpers, Grackle/Python/Hydra support, PCI fixup framework, global `pci_dram_offset`.

Integration role: central PHB discovery for CHRP `define_machine`, mapping host-bridge models to config access methods and OF ranges.

Risks: many machine-model string heuristics (`IBM,LongTrail`, `MOT`, `Pegasos`) because OF properties are insufficient. Some mappings are hard-coded physical addresses. `setup_peg2()` intentionally keeps a root node reference comment-wise, but actual lifecycle is easy to misread.

Study notes: this file is the best source for CHRP machine taxonomy. Follow `chrp_find_bridges()` top-down; the fixups at the end encode board-specific firmware/device mismatches.

## `sources/bpf-next/arch/powerpc/platforms/chrp/pegasos_eth.c`
Purpose: late platform-device registration for Pegasos II’s Marvell MV64361 Ethernet block, including SRAM ring-buffer enablement.

Important symbols/configuration: static platform devices for shared regs, MDIO (`orion-mdio`), and one Ethernet port (`eth_port1_device`), plus `Enable_SRAM()` which programs bridge registers to expose integrated SRAM to the Ethernet engine.

Dependencies: `mv643xx_eth` platform data definitions, PCI presence check for MV64360, direct MMIO register programming.

Integration role: synthesizes non-DT platform devices/resources for on-board Ethernet on Pegasos II systems.

Risks: hard-coded physical register windows and IRQ number 9. `platform_add_devices()` happens before SRAM enable attempt; failure downgrades SRAM settings after registration, so consumers must tolerate zeroed SRAM fields.

Study notes: useful example of older board code compensating for incomplete firmware descriptions by hand-creating devices.

## `sources/bpf-next/arch/powerpc/platforms/chrp/setup.c`
Purpose: main CHRP machine definition and platform bring-up.

Important symbols/configuration: `_chrp_type`, `define_machine(chrp)`, `chrp_setup_arch()`, IRQ discovery (`chrp_find_openpic`, `chrp_find_8259`, `chrp_init_IRQ`), CPU info printing, Pegasos console fixup, LongTrail Super I/O fixups, and briq restart path.

Dependencies: RTAS, MPIC, i8259, Hydra, OF tree, `chrp_find_bridges()`, RTC/NVRAM helpers, SMP ops when enabled.

Integration role: this is the top-level orchestration layer for CHRP boot: classifies machine model strings, installs firmware hooks, probes interrupt controllers, discovers PCI, and registers machine callbacks.

Risks: significant reliance on OF model strings and missing-device-tree workarounds. Interrupt setup has multiple fallback paths, including polling/no intack cases. `chrp_init()` uses `/chosen/linux,stdout-path` and name/type heuristics that may mis-detect serial consoles on odd firmware.

Study notes: read alongside `Kconfig` and `pci.c`. `_chrp_type` drives later ATA quirks and restart logic; `define_machine` is the canonical interface summary.

## `sources/bpf-next/arch/powerpc/platforms/chrp/smp.c`
Purpose: SMP callbacks for CHRP systems with OpenPIC.

Important symbols/configuration: `smp_chrp_kick_cpu()` writes CPU ID to `KERNELBASE` and flushes it; `chrp_smp_ops` delegates probe/message passing/setup to MPIC and timebase sharing to RTAS.

Dependencies: MPIC SMP helpers, RTAS timebase helpers, low-level memory-coherency assumptions around `KERNELBASE`.

Integration role: plugged from `setup.c` when MPIC-backed SMP is present.

Risks: the CPU kick path is very hardware/boot-protocol specific and opaque without the secondary CPU startup code. No NMI IPI support.

Study notes: minimal glue; important mostly because `setup.c` conditionally avoids it on Pegasos.

## `sources/bpf-next/arch/powerpc/platforms/chrp/time.c`
Purpose: CHRP RTC access layer, with OF-discovered I/O ports and MC146818-compatible register handling.

Important symbols/configuration: `chrp_time_init()` optionally remaps RTC/NVRAM address ports from DT, `chrp_cmos_clock_read/write()`, and `chrp_get_rtc_time()/chrp_set_rtc_time()` with BCD conversion and `rtc_lock`.

Dependencies: RTC register definitions, OF address lookup, port I/O, generic RTC lock.

Integration role: backs `ppc_md` RTC hooks for CHRP, using either legacy port constants or OF-provided addresses.

Risks: only handles year as 0-99 with Y2K-style `+100` for `<70`. Assumes MC146818 register semantics even for compatible alternatives.

Study notes: clock write ordering comment is important: DS12887 compatibility depends on exact control/freq release order.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/Kconfig`
Purpose: board selection menu for embedded 6xx/7xx/7xxx platforms.

Important symbols/configuration: umbrella `EMBEDDED6xx` depends on `PPC_BOOK3S_32 && BROKEN_ON_SMP`; board options include Linkstation, StorCenter, Holly, MVME5100, GameCube, Wii, and USB Gecko debug. Bridge helper symbols (`TSI108_BRIDGE`, `MPC10X_BRIDGE`, `GAMECUBE_COMMON`) encode shared infrastructure.

Dependencies: Kconfig only.

Integration role: declares which board families reuse MPIC, indirect PCI, udbg, and common Nintendo interrupt code.

Risks: `BROKEN_ON_SMP` signals these platforms are effectively UP-only overall, despite some files containing SMP-adjacent logic elsewhere.

Study notes: this menu explains why certain source files are grouped via shared symbols rather than separate subdirectories.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/Makefile`
Purpose: object list for embedded6xx boards and common Nintendo support.

Important symbols/configuration: maps config symbols to board object files, with `flipper-pic.o` shared by GameCube/Wii and `hlwd-pic.o` Wii-only.

Dependencies: board configs.

Integration role: shows code reuse boundaries inside the directory.

Risks: none beyond build composition.

Study notes: helpful for understanding which files are platform-common versus board-specific.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/flipper-pic.c`
Purpose: interrupt-controller driver for Nintendo Flipper PIC on GameCube/Wii.

Important symbols/configuration: 32 IRQ lines, register offsets `FLIPPER_ICR/IMR/RESET`, `irq_chip` ops for level-triggered handling, `irq_domain` creation, `flipper_pic_get_irq()`, and utility hooks `flipper_quiesce()`, `flipper_platform_reset()`, `flipper_is_reset_button_pressed()`.

Dependencies: OF parent compatibility `"nintendo,flipper-pi"`, MMIO helpers, generic irqdomain APIs.

Integration role: machine IRQ backend for GameCube and one of two controllers on Wii.

Risks: `BUG_ON` in probe path makes DT mismatches fatal. No `iounmap` on success by design, so controller stays permanently mapped. Reset button semantics depend on `FLIPPER_ICR_RSS` polarity.

Study notes: the controller is simple: pending = `ICR & IMR`, mapped as `IRQ_LEVEL`. Compare with `hlwd-pic.c` for Wii’s second controller.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/flipper-pic.h`
Purpose: declarations for Flipper PIC and reset-related helpers.

Important symbols/configuration: exported IRQ getter/probe and quiesce/reset-button helpers.

Dependencies: used by GameCube and Wii board files.

Integration role: small interface layer around the controller implementation.

Risks: none.

Study notes: header indicates Flipper PIC also provides platform reset/button functionality, not just IRQ delivery.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/gamecube.c`
Purpose: GameCube machine definition and minimal board control.

Important symbols/configuration: `define_machine(gamecube)`, reset/power-off/halt loops, `gamecube_probe()` enabling USB Gecko debug, `gamecube_shutdown()` quiescing Flipper PIC, and OF population for `"nintendo,flipper"` children.

Dependencies: Flipper PIC, USB Gecko udbg, OF platform bus, `pm_power_off`.

Integration role: binds Nintendo-specific interrupt, reset, and debug hooks into the generic PPC machine framework.

Risks: power-off is just an infinite spin; real power control is absent. Reset relies entirely on Flipper hardware reset write.

Study notes: intentionally thin; the real hardware logic lives in `flipper-pic.c` and `usbgecko_udbg.c`.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/hlwd-pic.c`
Purpose: interrupt-controller driver for Wii’s Hollywood PIC, including cascade mode from a parent interrupt.

Important symbols/configuration: Broadway/Starlet cause/mask registers, chained handler `hlwd_pic_irq_cascade()`, domain mapping, `hlwd_pic_get_irq()`, `hlwd_pic_probe()`, and `hlwd_quiesce()`.

Dependencies: OF discovery of `"nintendo,hollywood-pic"` nodes, IRQ parsing for cascaded instances, MMIO helpers.

Integration role: supplements Flipper PIC on Wii; handles Hollywood-originated interrupts and ensures Broadway owns unmasked lines by clearing Starlet masks.

Risks: `hlwd_pic_probe()` only retains the first compatible node with `interrupts` property; other instances are ignored. Chained handler logs spurious interrupts but otherwise assumes a strict level-trigger protocol.

Study notes: distinguish two modes: direct polling via `hlwd_pic_get_irq()` and cascaded dispatch via `hlwd_pic_irq_cascade()` when attached behind another controller.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/hlwd-pic.h`
Purpose: declarations for Wii Hollywood PIC support.

Important symbols/configuration: probe, IRQ getter, quiesce.

Dependencies: Wii board code.

Integration role: simple public surface for `hlwd-pic.c`.

Risks: none.

Study notes: exported API is intentionally smaller than Flipper’s because Hollywood PIC does not expose reset/button helpers here.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/holly.c`
Purpose: machine support for IBM PPC750GX/CL evaluation boards using the TSI108 bridge.

Important symbols/configuration: PCI bridge remap in `holly_remap_bridge()`, `holly_init_pci()`, MPIC+PCI cascade IRQ setup in `holly_init_IRQ()`, restart via `rfi` back to firmware, and machine-check recovery for PCI config faults.

Dependencies: TSI108 CSR/PCI/IRQ helpers, MPIC, OF, exception tables, MMU declarations.

Integration role: board-specific adaptation of the TSI108 bridge into Linux’s PCI and interrupt frameworks.

Risks: extensive hard-coded bridge register programming and physical addresses (`HOLLY_PCI_CFG_PHYS`). Restart path mutates bridge routing then jumps to firmware with handcrafted SRR0/SRR1. IRQ init has early returns that can leak OF node refs on error paths.

Study notes: `ppc750_machine_check_exception()` is notable: it only recovers faults covered by exception tables and clears TSI108 PCI config errors.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/linkstation.c`
Purpose: Buffalo Linkstation/Kurobox board support.

Important symbols/configuration: `define_machine(linkstation)`, OF platform population, MPC10x PCI bridge setup, MPIC ISU assignment, and AVR-mediated restart/power-off sequences.

Dependencies: MPIC, indirect PCI, `mpc10x.h`, UART-to-AVR helpers from `ls_uart.c`.

Integration role: connects board-level power-management and PHB discovery to common embedded 6xx infrastructure.

Risks: AVR command protocol is hard-coded and assumed reliable. PCI config base addresses are fixed. Bridge enumeration warns on missing `bus-range` but still uses defaults.

Study notes: study with `ls_uart.c`; that file provides the out-of-band microcontroller channel that makes restart/power-off work.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/ls_uart.c`
Purpose: AVR microcontroller UART interface for Linkstation watchdog and power commands.

Important symbols/configuration: `avr_uart_configure()`, `avr_uart_send()`, workqueue-based watchdog disarm sequence `wd_stop()`, OF lookup of `/soc10x/serial@80004500`, and `machine_late_initcall(linkstation, ls_uarts_init)`.

Dependencies: 8250 register definitions, OF resource mapping, workqueues, UART clock property, `mpc10x.h` exports.

Integration role: initializes the UART path used later by Linkstation restart/power-off routines and proactively disables the AVR watchdog after boot.

Risks: dereferences `clock-frequency` property without validating returned pointer length. Uses magic ASCII command string and repeated character writes; protocol correctness is hardware-specific. Initialization disables local IRQs briefly around UART reset.

Study notes: the watchdog disarm logic is worth tracing; it explains why `linkstation.c` can later send single-character control commands.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/mpc10x.h`
Purpose: shared constants and function declarations for MPC10x host bridge/EUMB platforms.

Important symbols/configuration: map A/B address windows, PCI config/data addresses, memory-controller registers, EUMB offsets, bridge device IDs, and AVR helper prototypes.

Dependencies: consumed by Linkstation/StorCenter and generic MPC10x helpers outside the prompt.

Integration role: hardware contract header for older embedded bridge-based boards.

Risks: this is foundational ABI: wrong map selection or offsets break PCI, interrupt acknowledge, or EUMB peripheral access.

Study notes: the map comments are high-value context for understanding hard-coded config addresses in board files.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/mvme5100.c`
Purpose: board support for Motorola/Emerson MVME5100 with HAWK bridge and cascaded 8259.

Important symbols/configuration: PHB discovery via `mvme5100_add_bridge()`, MPIC + i8259 cascade setup in `mvme5100_pic_init()`, restart register mapping, and OF bus population for `"hawk-bridge"` children.

Dependencies: HAWK PCI IDs, MPIC, i8259, indirect PCI, OF IRQ/address parsing, `udbg_progress`.

Integration role: machine definition that adapts HAWK host-bridge layout and interrupt topology into Linux.

Risks: `restart` is typed `u_char *` but assigned an `ioremap` result; works but is sloppy. Reads PHB BAR1 to derive `pci_membase`; bad firmware/programming leaves interrupt setup dead. Restart just toggles a board register then spins.

Study notes: compare with `storcenter.c`/`linkstation.c` for another MPIC + legacy bridge pattern, but MVME5100 uses explicit HAWK validation.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/storcenter.c`
Purpose: IOMEGA StorCenter board support.

Important symbols/configuration: OF population, MPC10x-based PCI setup using map B constants, MPIC init with PCI and internal interrupt ISUs, and simple restart loop setting `MSR_IP`.

Dependencies: `mpc10x.h`, MPIC, indirect PCI, OF.

Integration role: close sibling to Linkstation with different branding and interrupt geometry.

Risks: no explicit power-off/halt hooks beyond restart; comments still mention “turbostation,” suggesting copy-derived maintenance risk. PCI bridge setup is compiled out under `!CONFIG_PCI`.

Study notes: minimal board file; good to use for pattern recognition across MPC10x platforms.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/usbgecko_udbg.c`
Purpose: USB Gecko debug console backend over Nintendo EXI bus, supporting both early and normal `udbg`.

Important symbols/configuration: EXI register protocol constants, transaction engine `ug_io_transaction()`, adapter detection, FIFO-ready polling, character send/receive hooks, DT probe of `"nintendo,flipper-exi"`, and early-debug initialization under `CONFIG_PPC_EARLY_DEBUG_USBGECKO`.

Dependencies: EXI MMIO, OF mapping, `udbg` hooks, fixmap/BAT setup for early boot.

Integration role: enables low-level serial-style debug on GameCube/Wii even before full drivers exist.

Risks: busy-wait polling with fixed retry counts can drop characters silently. EXI protocol is hard-coded and assumes specific slot geometry. Early debug path depends on BAT mappings matching assembly setup.

Study notes: notable split between `ug_udbg_init()` for normal boot and `udbg_init_usbgecko()` for pre-MMU early boot continuity.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/usbgecko_udbg.h`
Purpose: public interface for USB Gecko debug init.

Important symbols/configuration: `ug_udbg_init()` becomes a stub unless `CONFIG_USBGECKO_UDBG`; `udbg_init_usbgecko()` always declared for early-debug code.

Dependencies: used by GameCube/Wii board files and possibly early boot code.

Integration role: keeps normal board code config-agnostic.

Risks: none.

Study notes: the conditional stub clarifies that runtime board code can call `ug_udbg_init()` unconditionally.

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/wii.c`
Purpose: Wii machine definition, hardware register mapping, reset/poweroff GPIO control, and dual interrupt-controller setup.

Important symbols/configuration: Hollywood control/GPIO MMIO offsets, `wii_ioremap_hw_regs()`, `wii_setup_arch()`, restart and power-off sequences, combined `wii_pic_probe()` calling both Flipper and Hollywood PIC probes, and OF population for `"nintendo,hollywood"`.

Dependencies: Flipper PIC, Hollywood PIC, USB Gecko udbg, OF resource mapping, `pm_power_off`.

Integration role: top-level Wii board glue between controller drivers and platform lifecycle hooks.

Risks: reset/poweroff are hard-coded register pokes with no fallback. `get_irq` stays `flipper_pic_get_irq`, so Hollywood interrupts rely on cascade routing rather than direct machine polling. Mapped control/GPIO pointers are never unmapped.

Study notes: power-off path explicitly transfers shutdown GPIO ownership to ARM/Starlet-facing registers before asserting it, which is a key platform detail.

## `sources/bpf-next/arch/powerpc/platforms/fsl_uli1575.c`
Purpose: Freescale-board-specific PCI fixups for ULI M1575/M5249/M5288/M5229 southbridge devices, plus primary-bus device exclusion policy.

Important symbols/configuration: PIRQ-to-8259 routing table, machine gating via `is_quirk_valid()`, multiple `DECLARE_PCI_FIXUP_*` hooks for bridge, SATA, PATA, RTC/trigger programming, special HPCD/Nemo variations, and `uli_init()` which installs `ppc_md.pci_exclude_device`.

Dependencies: PCI fixup framework, board `machine_is()` predicates, RTC CMOS macros, OF IRQ parsing for the HPCD SATA interrupt repair, `fsl_pci_primary`.

Integration role: compensates for southbridge firmware/hardware mismatches on several Freescale reference boards and filters out unwanted modem/HDA functions.

Risks: extremely board-specific magic offsets and IRQ mappings. `uli_init()` walks parent nodes assuming a `"uli1575"` node exists; behavior on malformed DTs is fragile. RTC setup relies on side effects through bridge dummy reads.

Study notes: this is a classic post-enumeration quirk file; read fixups in execution order: early bridge class/command, header-time routing/class corrections, final RTC/IRQ cleanup, then resume hooks.

## `sources/bpf-next/arch/powerpc/platforms/microwatt/Kconfig`
Purpose: Kconfig entry for the Microwatt FPGA SoC platform.

Important symbols/configuration: `CONFIG_PPC_MICROWATT` for `PPC_BOOK3S_64`, selecting native XICS/ICP/ICS, 16550 udbg, and common clock.

Dependencies: Kconfig only.

Integration role: enables a lean 64-bit Book3S platform with XICS interrupts instead of MPIC.

Risks: minimal here; selected interrupt stack drives later code assumptions.

Study notes: the native XICS selects explain why Microwatt files are much smaller than MPIC-heavy platforms.

## `sources/bpf-next/arch/powerpc/platforms/microwatt/Makefile`
Purpose: build list for Microwatt platform.

Important symbols/configuration: always builds `setup.o` and `rng.o`; `smp.o` only with `CONFIG_SMP`.

Dependencies: `CONFIG_SMP`.

Integration role: shows the platform has a tiny core plus optional SMP bootstrap.

Risks: none.

Study notes: minimal footprint matches the small platform abstraction.

## `sources/bpf-next/arch/powerpc/platforms/microwatt/microwatt.h`
Purpose: internal declarations for Microwatt RNG and SMP setup.

Important symbols/configuration: `microwatt_rng_init()`, `microwatt_init_smp()`.

Dependencies: shared by `setup.c`, `rng.c`, `smp.c`.

Integration role: small local interface.

Risks: none.

Study notes: header confirms the platform-specific responsibilities are intentionally narrow.

## `sources/bpf-next/arch/powerpc/platforms/microwatt/rng.c`
Purpose: enables hardware random seeding via Power ISA `DARN` on Microwatt.

Important symbols/configuration: `microwatt_get_random_darn()` executes `PPC_DARN(...,1)` and rejects `DARN_ERR`; `microwatt_rng_init()` retries up to 10 times before assigning `ppc_md.get_random_seed`.

Dependencies: `asm/archrandom.h`, `asm/cputable.h`, machine descriptor hooks.

Integration role: installs entropy support during early platform setup.

Risks: only exposes seed generation if at least one early DARN succeeds; failure is silent. Assumes DARN is implemented and conditioned mode 1 is valid.

Study notes: very small but useful example of platform code wiring a CPU instruction into generic kernel entropy hooks.

## `sources/bpf-next/arch/powerpc/platforms/microwatt/setup.c`
Purpose: Microwatt machine definition and basic boot hooks.

Important symbols/configuration: `microwatt_init_IRQ()` uses `xics_init()`, `microwatt_probe()` optionally starts SMP setup, `microwatt_setup_arch()` enables RNG, `microwatt_idle()` executes `wait` after `prep_irq_for_idle_irqsoff()`, and `define_machine(microwatt)`.

Dependencies: OF platform population, XICS, udbg, Microwatt RNG/SMP helpers.

Integration role: top-level platform registration for Microwatt SoCs.

Risks: power-save path uses raw `wait` with minimal surrounding logic; correctness depends on generic idle prep helper. Probe always returns success once compatible.

Study notes: the platform deliberately offloads most work to generic XICS and OF-default population.

## `sources/bpf-next/arch/powerpc/platforms/microwatt/smp.c`
Purpose: SMP bootstrap for Microwatt using XICS plus a simple SYSCON CPU-control register.

Important symbols/configuration: `microwatt_smp_ops`, hard-coded `SYSCON_BASE/LENGTH` and `SYSCON_CPU_CTRL`, `microwatt_init_smp()` which early-ioremaps SYSCON, counts CPUs, patches instructions at `KERNELBASE`, enables secondary CPUs, and waits for `__secondary_hold_acknowledge`.

Dependencies: early ioremap, XICS SMP probe/setup, PowerPC opcode macros, `smp_generic_kick_cpu`, global secondary-hold symbols.

Integration role: platform-specific piece that actually releases additional Microwatt CPUs before generic SMP code takes over.

Risks: hard-coded SYSCON address is marked `XXX get from device tree`. Writing bootstrap instructions to address 0/`KERNELBASE` is highly sensitive. Timeout is fixed and only logs via missing ack behavior implicitly.

Study notes: this file is the clearest platform-specific hardware contract for Microwatt beyond XICS.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/Kconfig`
Purpose: platform and feature selection for PA Semi PWRficient systems.

Important symbols/configuration: `CONFIG_PPC_PASEMI` selects MPIC, forced PCI, hash MMU, broken MPIC regread handling; submenu enables Nemo motherboard support, IOMMU, forced-DMA-through-IOMMU, and GPIO-backed MDIO.

Dependencies: Kconfig only.

Integration role: explains optional code paths in `pci.c`, `iommu.c`, `gpio_mdio.c`, and Nemo-specific branches in `setup.c`.

Risks: IOMMU force option changes DMA behavior materially; Nemo option implies southbridge/i8259 workarounds.

Study notes: use this section to map which runtime branches are compile-time gated.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/Makefile`
Purpose: build composition for PA Semi platform support.

Important symbols/configuration: core objects include setup, PCI, time, idle, powersave, IOMMU, DMA library, misc; optional GPIO MDIO and MSI support depend on config.

Dependencies: config-controlled object selection.

Integration role: shows PA Semi platform is large and subsystem-heavy compared with Microwatt or embedded6xx boards.

Risks: none.

Study notes: the presence of `powersave.o` assembly plus `idle.o` hints at split C/asm idle-mode handling.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/dma_lib.c`
Purpose: shared DMA-engine utility library for PA Semi SoCs, handling channel/ring/flag/function allocation and MMIO access.

Important symbols/configuration: exported register accessors (`pasemi_read/write_*_reg`), channel alloc/free (`pasemi_dma_alloc_chan/free_chan`), ring/buffer allocators, start/stop helpers, flag/function allocation, and one-time `pasemi_dma_init()` which finds PCI devices, maps IOB/MAC/DMA resources, initializes channel bitmaps, and enables TX/RX sections.

Dependencies: PA Semi PCI device IDs, OF mapping fallbacks, coherent DMA API, IRQ mapping, bitmap helpers, `asm/pasemi_dma.h`, `machine_is(pasemi)`.

Integration role: platform-internal service layer likely used by network/storage drivers needing PA Semi DMA hardware.

Risks: several boundary bugs are visible in this file alone. `pasemi_alloc_rx_chan()` compares against `MAX_TXCH` instead of `MAX_RXCH`; `pasemi_dma_free_buf()` passes `handle` as CPU address to `dma_free_coherent()` instead of the original buffer pointer; `pasemi_dma_alloc_fun()/free_fun()` use `MAX_FLAGS` bounds instead of `MAX_FUN`. Init locking uses `spin_lock()` around operations that can sleep (`pci_get_device`, `ioremap`, `cond_resched` elsewhere not in lock, but allocation/map calls here), which is suspicious.

Study notes: track resource lifetime carefully. `map_onedev()` demonstrates firmware fallback mapping based on `devfn`, another sign of legacy firmware accommodation.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/gpio_mdio.c`
Purpose: bit-banged MDIO bus driver over PA Semi GPIO pins.

Important symbols/configuration: GPIO register access helpers, `struct gpio_priv` holding `mdc_pin/mdio_pin`, manual Clause 22 transaction sequencing in `bitbang_pre()`, read/write/reset callbacks, `gpio_mdio_probe()` creating an `mii_bus`, and module init mapping `"1682m-gpio"` or `"pasemi,pwrficient-gpio"` registers.

Dependencies: phylib/MDIO core, OF MDIO registration, platform driver framework, GPIO MMIO block.

Integration role: allows Ethernet PHY management on platforms where MDIO is exposed only via GPIO lines.

Risks: timing is fixed with `udelay(1)` and may be marginal on some systems. `gpio_mdio_probe()` assumes DT properties exist and dereferences them directly. Error path uses `kfree(new_bus)` instead of `mdiobus_free(new_bus)`, which is inconsistent. Global `gpio_regs` means only one controller instance is really supported.

Study notes: good example of legacy board code preferring hand-rolled bit-banging over generic `mdio-bitbang` helpers.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/idle.c`
Purpose: selects and installs PA Semi idle/powersave behavior plus system-reset wake handling.

Important symbols/configuration: sleep mode table (`spin`, `doze`), `pasemi_system_reset_exception()` which turns wakeup system resets into recoverable returns and restores astate, `pasemi_idle_init()` installing `ppc_md.power_save`, and `early_param("idle", idle_param)` for mode selection.

Dependencies: PA Semi asm idle entry points from `pasemi.h`, CPU frequency hooks when enabled, exception register helpers.

Integration role: machine-late init hook that converts platform-specific low-power mechanics into the generic idle loop.

Risks: only two modes exposed; without cpufreq, powersaving is disabled silently to spin. Correctness depends on `SRR1_WAKEMASK` interpretation and external astate machinery.

Study notes: pair with `powersave.S`; C selects the mode and handles wakeup exceptions, asm performs the actual MSR/power instruction sequence.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/iommu.c`
Purpose: early IOMMU implementation for the PA Semi IOB address-translation hardware.

Important symbols/configuration: page geometry (`IOBMAP_PAGE_SHIFT`), IOB register offsets, custom `iommu_table_ops` (`iobmap_build/free`), table setup, PCI DMA setup callbacks, `iob_init()` allocating L2 tables + dummy page and programming L1 entries/translation window, and `iommu_init_early_pasemi()` which enables it unless disabled.

Dependencies: memblock, generic PPC IOMMU framework, PA Semi PCI controller ops, firmware feature checks, MMIO access.

Integration role: installs the DMA translation backend for PA Semi PCI devices, with special bypass for the DMA engine unless forced or under LPAR.

Risks: early-boot only, hard-coded IOB MMIO base, and lots of raw register programming. Translation invalidation is per-entry and potentially expensive. The 2G window and table allocation are fixed-size assumptions. If `CONFIG_PPC_PASEMI_IOMMU` is off, behavior is silently skipped.

Study notes: focus on how `iommu_table_iobmap` is exposed via `set_iommu_table_base()` and how the DMA-engine exception is encoded in `pci_dma_dev_setup_pasemi()`.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/misc.c`
Purpose: registers board-specific I2C children under PA Semi PCI I2C adapters.

Important symbols/configuration: compatibility-to-driver mapping table (`dallas,ds1338` -> `ds1338`), `find_i2c_driver()`, and `pasemi_register_i2c_devices()` which walks PCI device `0xa003`, inspects child DT nodes, parses addresses/IRQs, and calls `i2c_register_board_info()`.

Dependencies: only built with `CONFIG_I2C_BOARDINFO`, uses PCI-to-OF mapping and I2C board-info APIs.

Integration role: supplements incomplete/nonstandard bus descriptions by seeding I2C clients manually.

Risks: limited to a tiny compatibility table. Uses PCI function number as I2C bus number assumption. Skips invalid nodes with warnings but no stronger validation.

Study notes: this file exists because “official bus bindings” were lacking; it is compatibility glue rather than a general discovery mechanism.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/msi.c`
Purpose: MSI support for PA Semi MPIC systems.

Important symbols/configuration: 16-vector chunk allocation policy, magic MSI address `0xfc080000`, IRQ chip wrapper around MPIC + PCI MSI masking, setup/teardown callbacks installing virq mappings from MPIC MSI bitmap, and `mpic_pasemi_msi_init()` which attaches these callbacks to all PHBs.

Dependencies: MPIC internals, MSI bitmap allocator, PCI MSI core, hose list traversal.

Integration role: gives PA Semi PCI devices message-signaled interrupt capability using MPIC-managed sources.

Risks: allocates 16 hwirqs per MSI descriptor regardless of actual vector need, which can waste scarce MSI space. Comments say MSI-X is “untested.” Shared global `msi_mpic` assumes one relevant MPIC instance.

Study notes: key conceptual point is that device MSI data is an offset (`hwirq - 0x200`) written to a fixed address, not a fully formed vector.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/pasemi.h`
Purpose: internal declarations for PA Semi platform files.

Important symbols/configuration: boot-time helpers, PCI config address mapper, register mapping init, power-saving asm entries, optional astate helpers, and exported `pasemi_pci_controller_ops`.

Dependencies: shared by most PA Semi source files.

Integration role: local contract header stitching together setup, PCI, idle, time, and IOMMU code.

Risks: none directly.

Study notes: the conditional `check_astate/restore_astate` stubs explain why idle code can compile without cpufreq support.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/pci.c`
Purpose: PA Semi PCI host bridge implementation, including config-space access, errata workaround, Nemo SB600 scan quirk, and root bus creation.

Important symbols/configuration: `pa_pxp_ops`, `PA_PXP_CFA` address formula, offset validity rules (device 0 function 0 spans 8KB), workaround for erratum 5945 on root ports, optional `sb600_set_flag()` for Nemo, and `pas_pci_init()` / `pasemi_pci_getcfgaddr()`.

Dependencies: OF rootbus node `"pasemi,rootbus"`, ISA bridge discovery, `pasemi_pci_controller_ops`, machine config `CONFIG_PPC_PASEMI_NEMO`.

Integration role: primary PHB discovery/config backend for all PA Semi boards.

Risks: many hard-coded assumptions: config space at `0xe0000000`, root ports at slots 16/17 funcs <4, and SB600 behind bus 5. Workaround_5945 does read-modify-write on config space and may have side effects if applied too broadly.

Study notes: this file is where PA Semi diverges most from generic PCI host code; understand it before reading higher-level setup or device quirks.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/powersave.S`
Purpose: assembly implementation of PA Semi idle/powersave entry paths.

Important symbols/configuration: raw power opcodes (`DOZE`, `NAP`, `SLEEP`, `RVW`), common `PRE_SLEEP_SEQUENCE`, exported `idle_spin` and `idle_doze`, and `sleep_common` which disables translation/interrupt bits, optionally gates on `check_astate`, branches to the power-mode stub, then restores MSR/LR.

Dependencies: PowerPC asm macros, PA Semi cpufreq `check_astate`, `sleep_common` caller from C.

Integration role: the actual architecture-level transition into low-power mode chosen by `idle.c`.

Risks: extremely sensitive to MSR handling and stack layout. It loops forever after executing `DOZE` in `_doze`, relying on wakeup via system reset exception to recover control.

Study notes: pair with `pasemi_system_reset_exception()` in `idle.c`; the asm does not preserve `nip`, so C wake logic repairs return flow.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/setup.c`
Purpose: top-level PA Semi machine definition, restart/shutdown logic, interrupt setup, SMP timebase coordination, machine-check diagnostics, and OF platform publication.

Important symbols/configuration: `define_machine(pasemi)`, `pas_probe()`, `pas_setup_arch()`, `pas_init_IRQ()`, `pas_machine_check_handler()`, optional Nemo shutdown/RTC/i8259 cascade pieces, MCE register capture via `pas_setup_mce_regs()`, and SMP ops including custom timebase transfer.

Dependencies: MPIC, i8259 for Nemo, IOMMU early init, PA Semi PCI/idle/time helpers, OF device population, PCI device IDs for error register discovery.

Integration role: central platform orchestration for PA Semi SoCs, including special-case Nemo behavior.

Risks: many hard-coded MMIO addresses (`reset_reg`, Nemo PLD, various MCE config offsets). `pas_machine_check_handler()` only treats recoverability based on SRR1 bit state after dumping extensive diagnostics. NMI support depends on MPIC “nmi-source” property and direct `mpic_get_mcirq()` inspection.

Study notes: this is the platform hub. Follow lifecycle: `pas_probe()` does earliest compatibility/IOMMU decisions; `pas_setup_arch()` maps reset; `pas_init_IRQ()` builds MPIC/Nemo cascade; late init publishes devices and MCE debug mappings.

## `sources/bpf-next/arch/powerpc/platforms/pasemi/time.c`
Purpose: placeholder boot-time clock for PA Semi.

Important symbols/configuration: `pas_get_boot_time()` always returns `2006-01-01 12:00:00`.

Dependencies: generic `mktime64`.

Integration role: satisfies `ppc_md.get_boot_time` until a real RTC path exists elsewhere.

Risks: obviously fake time; any early consumers get a constant timestamp.

Study notes: this is a temporary stub, not real hardware support.

## `sources/bpf-next/arch/powerpc/platforms/powermac/Kconfig`
Purpose: PowerMac platform Kconfig and related sub-options.

Important symbols/configuration: `CONFIG_PPC_PMAC` selects ADB/CUDA reset, MPIC, forced PCI, indirect PCI or U3 DART depending on width, hash MMU, and zone DMA; `CONFIG_PPC_PMAC64` adds MPIC U3 HT IRQs and 970 nap; `CONFIG_PPC_PMAC32_PSURGE` enables powersurge SMP upgrade-card support.

Dependencies: Kconfig only.

Integration role: governs major architectural split between 32-bit/64-bit PowerMac support and optional upgrade-card SMP code.

Risks: defaults `y`, so PowerMac support is broadly included on matching architectures.

Study notes: selected symbols forecast heavy reliance on MPIC and legacy Apple buses in later files.

## `sources/bpf-next/arch/powerpc/platforms/powermac/Makefile`
Purpose: build composition for PowerMac platform code.

Important symbols/configuration: special CFLAGS for `bootx_init.o` (`-fPIC`, no stack protector, optional tracing disable/KASAN tweaks), core object list, conditional `nvram.o`, `bootx_init.o` only on PPC32, and `smp.o` with `CONFIG_SMP`.

Dependencies: multiple config symbols.

Integration role: identifies early-boot object special treatment and core PowerMac platform surface.

Risks: early boot object must remain instrumentation-safe; the Makefile explicitly enforces that.

Study notes: the build flags are part of the ABI for `bootx_init.c` relocation logic.

## `sources/bpf-next/arch/powerpc/platforms/powermac/backlight.c`
Purpose: common in-kernel backlight mediation for PowerMac laptops, including legacy PMU-facing brightness semantics.

Important symbols/configuration: global `pmac_backlight`, mutex `pmac_backlight_mutex`, worker-based brightness change handlers from interrupt context, `kernel_backlight_disabled` atomic gate, `pmac_has_backlight_type()`, and legacy 0-15 brightness conversion helpers.

Dependencies: backlight core, OF node `"backlight"`, PMU/ADB-related callers elsewhere, exported symbols for other drivers.

Integration role: shared policy layer between platform input/PMU events and the active backlight device driver.

Risks: comments explicitly accept races for queued key events. `pmac_has_backlight_type()` does not check for missing backlight node before `of_property_match_string()`. Backlight disable/enable is reference-counted via atomic inc/dec without saturation checks.

Study notes: key distinction is between modern backlight ops and old PMU-era brightness ABI. Workers exist because some entry points are called in interrupt context.

## `sources/bpf-next/arch/powerpc/platforms/powermac/bootx_init.c`
Purpose: very early BootX bootloader handoff code for 32-bit PowerMac, converting BootX boot-info/device-tree blobs into a flattened device tree and transferring control to the real kernel entry.

Important symbols/configuration: BootX compatibility/version macros, optional text console `bootx_printf()`, early property/tree scanners (`bootx_early_getprop`, `bootx_scan_dt_build_strings`, `bootx_scan_dt_build_struct`), flattened DT builder `bootx_flatten_dt()`, display/chosen property augmentation, and final `bootx_init()` which relocates GOT, sets up btext, validates boot info, touches mappings for old BootX, prepares boot params, optionally prepares BATs, then jumps to `__start()`.

Dependencies: BootX structs from `asm/bootx.h`, OF flat-tree token format, btext console, relocation helpers, low-level entrypoint `__start`.

Integration role: this is the compatibility bridge from the classic Mac BootX bootloader environment to the normal Linux early boot ABI.

Risks: extremely fragile early-boot code with manual memory layout, relocation, BAT assumptions, and direct parsing of BootX-specific tree structures. Several old-BootX compatibility paths depend on firmware quirks. Any mismatch in flattened DT offsets/tokens breaks boot before normal diagnostics exist.

Study notes: follow the dataflow: BootX blob -> collect string table -> emit OF flat tree -> reserve memory -> transfer to `__start`. The Makefile flags matter because this object runs before the usual kernel environment exists.
