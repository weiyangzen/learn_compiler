## `sources/bpf-next/arch/powerpc/platforms/powermac/cache.S`
- Purpose: low-level cache shutdown paths for PowerMac sleep, PMU-based CPU frequency transitions, and CPU offline. `_GLOBAL(flush_disable_caches)` dispatches to PPC32 implementations or returns immediately on non-`CONFIG_PPC_BOOK3S_32`.
- Important symbols/config: `flush_disable_75x` handles G3/740/7410-era parts; `flush_disable_745x` handles 745x via `CPU_FTR_SPEC7450`. Feature sections gate alternate code with `CPU_FTR_L2CR`, `CPU_FTR_ALTIVEC`, `CPU_FTR_L3CR`.
- Dependencies: relies on SPR/HID/L2CR/L3CR register definitions from `<asm/processor.h>`, `<asm/cputable.h>`, `<asm/feature-fixups.h>`, plus ROM reads at physical `0xfff00000` for displacement flush behavior.
- Integration role: called from sleep/offline assembly paths (`sleep.S`) before relocation is disabled; code is carefully arranged so L2/L3 disable sequences run from L1-only aligned snippets.
- Risks: extremely hardware-revision-specific; comments note known flush bugs on 750FX and 745x. Several sequences depend on exact cache geometry assumptions and ROM accessibility, so changes risk silent corruption or hang.
- Study notes: follow MSR transitions first (`EE`/`DR` off), then HID0/DPM/prefetch shutdown, then L1/L2/L3 flush-disable ordering. The aligned self-branching fragments are there because code fetch must survive while higher caches are being disabled.

## `sources/bpf-next/arch/powerpc/platforms/powermac/feature.c`
- Purpose: central PowerMac feature-control layer. It maps motherboard/model detection to per-platform callbacks for enabling/disabling on-board devices, sleep/wake plumbing, GPIO/FCR toggles, modem/SCC/IDE/USB/FireWire/GMAC control, and some CPU reset support.
- Important symbols/config: global `feature_lock`; `macio_chips[]`; `pmac_mb` with `model_id`, `features`, `board_flags`; dispatcher `pmac_do_feature_call()`. Large `#ifndef CONFIG_PPC64` / `#ifdef CONFIG_PPC64` split separates classic Core99/KeyLargo behavior from G5/K2/Shasta behavior.
- Dependencies: Open Firmware device tree (`device_node`, compatibility checks, properties), mapped mac-io registers via `MACIO_*` macros, UniNorth registers via `UN_*`, PMU helpers, PCI helpers, DBDMA register layout, and low I2C support.
- Integration role: this is the platform control plane used by setup, PCI bringup, sleep, pfunc infrastructure, serial shutdown, and drivers that call `pmac_call_feature()`. `probe_macios()`, `probe_uninorth()`, `probe_motherboard()`, and `set_initial_features()` build the runtime hardware model very early.
- Risks: heavy use of hard-coded delays, magic register bits, and device-tree naming assumptions. Many callbacks mutate shared silicon state under one coarse spinlock; ordering mistakes can break resume or device discovery. Some comments explicitly document partially understood hardware behavior.
- Study notes: read top-down in three passes: discovery (`probe_*`), feature callback implementations by chipset family, then feature tables/model tables. The `pmac_mb_defs[]` table is the key map from OF model strings to behavior sets.

## `sources/bpf-next/arch/powerpc/platforms/powermac/low_i2c.c`
- Purpose: synchronous low-level PowerMac I2C abstraction spanning Keywest MMIO controllers, PMU-mediated I2C, and SMU-mediated I2C, plus platform-function execution over those busses.
- Important symbols/config: `struct pmac_i2c_bus`; host-specific state `struct pmac_i2c_host_kw`; public API `pmac_i2c_find_bus`, `pmac_i2c_open/close/setmode/xfer`, adapter mapping helpers, and pfunc glue in `pmac_i2c_pfunc_handlers`. `pmac_i2c_force_poll` forces early polling until platform devices exist.
- Dependencies: Linux I2C adapter types, OF tree walking, IRQ/timer/completion primitives, PMU/SMU command APIs, `pmf_*` platform-function core, and KeyLargo/UniNorth MMIO definitions.
- Integration role: early machine init probes all bus types, registers synthetic `i2c-powermac` platform devices later, and registers pfunc drivers for a whitelist of I2C-controlled devices such as hwclock, voltage, and temp-monitor nodes.
- Risks: Keywest state machine is timing-sensitive and has dual IRQ/polling modes; the code explicitly uses bogus busy loops when timebase/scheduling cannot be trusted. PMU transfers are retried with long sleeps and small payload limits. Bus discovery on multibus setups depends on OF `reg` encoding conventions.
- Study notes: the file has three layers: transport backends (`kw_*`, `pmu_*`, `smu_*`), generic bus API, and pfunc opcode handlers. For behavior questions, inspect `pmac_i2c_xfer()` plus the selected backend rather than the platform-device layer.

## `sources/bpf-next/arch/powerpc/platforms/powermac/nvram.c`
- Purpose: PowerMac NVRAM backend selection and access, including Core99 flash-backed banked NVRAM, direct/indirect MMIO NVRAM, and PMU-mediated fallback on PPC32.
- Important symbols/config: `NVRAM_SIZE`, CHRP/Core99 header structs, `core99_nvram_*` read/write/size/sync helpers, bank-specific flash ops (`sm_*`, `amd_*`), `lookup_partitions()`, `pmac_nvram_init()`, and exported XPRAM helpers.
- Dependencies: `ppc_md` machine descriptor hooks are filled here (`nvram_read_val`, `nvram_write_val`, `nvram_sync`, `machine_shutdown`), plus OF resource lookup, PMU commands, memblock allocation, MMIO, and partition parsing based on CHRP headers.
- Integration role: setup calls `pmac_nvram_init()` during arch setup. On Core99, the code mirrors active bank contents into RAM, updates checksums/generation on sync, flips banks, erases/writes flash, and exposes partition offsets for OF/XPRAM/NR consumers.
- Risks: flash programming is fully hand-rolled with busy-wait timeouts and post-write memcmp verification. There is a likely bank-selection bug pattern in `sm_*`/`amd_*`: they compute `base` from `core99_bank` instead of the `bank` argument, which matters because `core99_nvram_sync()` flips `core99_bank` before calling them. Partition scanning trusts on-media headers and steps by `hdr->len * 0x10`.
- Study notes: separate “logical API in RAM” from “physical flash sync.” The Core99 path is safest to study via `core99_nvram_setup()` then `core99_nvram_sync()`. For classic machines, the direct/indirect/PMU cases are thin wrappers around `ppc_md`.

## `sources/bpf-next/arch/powerpc/platforms/powermac/pci.c`
- Purpose: PowerMac PCI host bridge setup and fixups across Bandit/Chaos/Grackle/UniNorth on PPC32 and U3 AGP/HT plus U4 PCIe on PPC64.
- Important symbols/config: `pmac_add_bridge()`, `pmac_pci_init()`, `pmac_pci_controller_ops`, per-host config-space ops (`macrisc_pci_ops`, `chaos_pci_ops`, `u3_ht_pci_ops`, `u4_pcie_pci_ops`), and several fixups (`fixup_k2_sata`, `fixup_u4_pcie`, CardBus/IDE/USB fixups on PPC32).
- Dependencies: OF PCI tree and ranges parsing, early config access helpers, PowerMac feature calls for powering GMAC/FireWire, PCI core fixup macros, and host-bridge-specific register mappings.
- Integration role: `setup.c` wires `discover_phbs` to `pmac_pci_init()`. The code discovers PHBs from OF, sets config-space access methods, normalizes bus ranges, installs PCI/OF matching helpers, and performs platform-specific enable/disable after enumeration.
- Risks: bridge-specific config-space addressing is hardware-sensitive; even comments note UniNorth readback quirks and U4 hidden root-bridge topology. PPC32 enable hooks intentionally power devices on and off around probing, so sequencing bugs can leave config space stale or inaccessible.
- Study notes: read by bridge family. The most architecture-specific logic lives in config accessors; the most integration-heavy logic lives in `pmac_pci_enable_device_hook()` and `pmac_pcibios_after_init()`.

## `sources/bpf-next/arch/powerpc/platforms/powermac/pfunc_base.c`
- Purpose: installs concrete platform-function handlers for mac-io GPIO/MMIO nodes and UniNorth MMIO nodes so OF “platform-do-*” programs can execute against real registers.
- Important symbols/config: GPIO IRQ adapter `macio_gpio_irq`, handler tables `macio_gpio_handlers`, `macio_mmio_handlers`, `unin_mmio_handlers`, and init entry `pmac_pfunc_base_install()`. Uses global `feature_lock` from `feature.c`.
- Dependencies: `macio_chips[]`, `uninorth_node/base`, OF child enumeration, and the generic PMF engine (`pmf_register_driver`, `pmf_do_functions`).
- Integration role: bridges OF-described platform functions into executable callbacks early in boot; suspend/resume helpers replay `PMF_FLAGS_ON_SLEEP` / `PMF_FLAGS_ON_WAKE` for registered nodes.
- Risks: handlers assume register offsets from OF are trustworthy; old-style GPIO offsets are massaged with a hard-coded `0x50` bias. IRQ enable/disable reparses the IRQ every time and ties `request_irq()` lifetime to PMF registration.
- Study notes: this file is thin glue. The important relationship is “PMF opcode parsed in `pfunc_core.c` -> handler here -> `MACIO_*`/`UN_*` register access under `feature_lock`.”

## `sources/bpf-next/arch/powerpc/platforms/powermac/pfunc_core.c`
- Purpose: generic parser/runtime for PowerMac platform functions stored in OF properties named `platform-do-*`, with dispatch to driver-specific handler tables and optional IRQ-client support.
- Important symbols/config: PMF opcode constants `PMF_CMD_*`, parser table `pmf_parsers[]`, object model `pmf_device` / `pmf_function`, registration API `pmf_register_driver()`, execution APIs `pmf_do_functions()`, `pmf_call_function()`, and IRQ client APIs.
- Dependencies: OF properties/phandles, module refcounting, krefs, per-device handler tables from files like `pfunc_base.c` and `low_i2c.c`.
- Integration role: this is the interpreter for Apple’s embedded platform microprograms. Other PowerMac subsystems register handler backends; this core parses property blobs once, stores function objects, then replays them on init/sleep/wake/on-demand/interrupt events.
- Risks: file header already admits missing race/refcount/locking cleanup. `pmf_find_device()` increments refs while callers may already hold `pmf_lock`, and function execution drops the spinlock around callbacks, so lifetime rules are subtle. Parser trusts 32-bit aligned property payloads and implements only supported opcodes.
- Study notes: start with `pmf_register_driver()` and `pmf_add_function_prop()` to see how OF properties become `pmf_function`s, then `pmf_parse_one()` to understand command execution. The handler ABI is defined by the parser call sites, not by separate schema in this file.

## `sources/bpf-next/arch/powerpc/platforms/powermac/pic.c`
- Purpose: interrupt controller support for PowerMac, covering legacy Apple PICs on PPC32 and MPIC-based Core99/G5 systems.
- Important symbols/config: PPC32 path defines `struct pmac_irq_hw`, cached/lost interrupt bitmaps, `pmac_pic` irq_chip, legacy probe `pmac_pic_probe_oldstyle()`, and PM suspend syscore hooks. MPIC path uses `pmac_setup_one_mpic()` and `pmac_pic_probe_mpic()`.
- Dependencies: OF interrupt parsing, irq domains, raw MMIO access to Apple PIC registers, MPIC framework, and PowerMac feature calls to enable MPIC blocks.
- Integration role: `setup.c` uses `pmac_pic_init()` as `init_IRQ`. The code also adjusts OF IRQ workaround flags for oldworld/newworld/BootX cases, supplies `ppc_md.get_irq`, and handles cascaded Gatwick/secondary PIC topologies.
- Risks: legacy lost-interrupt replay is manual and tied to cached masks; retrigger logic for cascaded sources is delicate. Oldworld IRQ parsing walks parent PCI nodes to work around missing properties, so OF oddities directly affect correctness.
- Study notes: there are effectively two drivers in one file. For PPC32, follow mask/ack/retrigger plus `pmac_pic_get_irq()`. For newer systems, the interesting part is detection/initialization of MPIC instances and NMI hookup.

## `sources/bpf-next/arch/powerpc/platforms/powermac/pmac.h`
- Purpose: local header for the powermac platform directory, declaring cross-file entry points and shared globals used by `setup.c` and companion source files.
- Important symbols/config: exported state such as `pmac_newworld`, `psurge_secondary_virq`, `pmac_pci_controller_ops`, and prototypes for feature, PCI, NVRAM, PIC, SMP, and time functions.
- Dependencies: includes `<asm/pmac_feature.h>` and core PCI/IRQ headers; this header is platform-local glue rather than a public UAPI/kernel-wide interface.
- Integration role: provides the common contract across the platform implementation files in this group.
- Risks: declarations include some symbols not visibly defined in this subset (`pmac_nvram_update`, bytewise NVRAM helpers), so consumers depend on broader repo consistency.
- Study notes: useful as an index of platform subsystems and their init ordering hooks.

## `sources/bpf-next/arch/powerpc/platforms/powermac/setup.c`
- Purpose: top-level PowerMac machine definition and early boot orchestration: platform probe, feature init, arch setup, CPU info, restart/poweroff paths, OF device instantiation, and console selection.
- Important symbols/config: `pmac_probe()`, `pmac_init()`, `pmac_setup_arch()`, `define_machine(powermac)`, `sys_ctrler`, `pmac_newworld`, and root-device helper `note_bootable_part()`.
- Dependencies: almost every other powermac subsystem here: `pmac_feature_init`, `pmac_nvram_init`, `pmac_pci_init`, `pmac_pic_init`, SMP init, CUDA/PMU/SMU power-control hooks, OF APIs, and debug console helpers.
- Integration role: this is the entry point binding the whole platform into the generic PowerPC machine framework. `pmac_probe()` decides machine compatibility; `define_machine` wires callbacks for IRQ, PCI, time, power, feature calls, and platform-specific post-PCI work.
- Risks: initialization order is critical and explicit. Some early decisions depend on fragile OF properties (`interrupt-controller`, `linux,stdout-path`, `model`, cache nodes). Restart/poweroff fall through to infinite loops if controller-specific backend is unavailable.
- Study notes: read in lifecycle order: `pmac_probe()` -> `pmac_init()` -> `pmac_setup_arch()` -> machine callbacks. The `pmac_show_cpuinfo()` path is a good summary of what the platform thinks it discovered.

## `sources/bpf-next/arch/powerpc/platforms/powermac/sleep.S`
- Purpose: PPC32 low-level sleep entry/resume code for PowerBook/Core99-class machines, including CPU state save, wake-vector installation, cache shutdown, and post-ROM resume reconstruction.
- Important symbols/config: `low_sleep_handler`, `low_cpu_offline_self`, `core99_wake_up`, `grackle_wake_up`, and the `sleep_storage` save area with fixed offsets `SL_*`. Compiled only for `CONFIG_PPC_BOOK3S_32`; gated by `CONFIG_PM`, `CONFIG_CPU_FREQ_PMAC`, or hotplug/offline support.
- Dependencies: cache helpers from `cache.S` (`flush_disable_caches`), CPU setup helpers (`__save_cpu_setup`, `__restore_cpu_setup`, `__inval_enable_L1`, `load_segment_registers`), BAT/MMU feature fixups, and ROM wakeup conventions.
- Integration role: `low_sleep_handler` is the last-stage CPU path invoked near PMU sleep; it saves architectural state, programs firmware-visible wake vectors at physical `0`/`4` and `0x80`/`0x84`, powers the core down, then resumes through firmware into `core99_wake_up` or `grackle_wake_up`.
- Risks: entirely architecture- and firmware-convention-dependent. Wrong BAT/TB/MSR restore ordering can wedge resume irrecoverably. The infinite sleep loop after setting `MSR_POW` intentionally tolerates spurious wakeups; altering it is dangerous.
- Study notes: the file is split cleanly into suspend save/setup, sleep entry, and resume restore. The distinction between Core99 wake vector format and older Grackle/Wallstreet format is central.
