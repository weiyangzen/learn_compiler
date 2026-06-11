## `sources/bpf-next/drivers/spmi/spmi-pmic-arb.c`
- Purpose: Qualcomm PMIC Arbiter SPMI controller driver. It translates Linux SPMI core operations into arbiter register transactions and also exposes PMIC peripheral interrupts through an IRQ domain.
- Important symbols: `struct spmi_pmic_arb`, `struct spmi_pmic_arb_bus`, `struct pmic_arb_ver_ops`, APID/PPID mapping helpers, `pmic_arb_read_cmd`/`write_cmd`/`cmd`, and IRQ handlers like `pmic_arb_chained_irq`, `qpnpint_irq_*`.
- Versioning/configuration: hardware version gates choose `pmic_arb_v1/v2/v3/v5/v7/v8`; DT properties `qcom,channel` and `qcom,ee` are mandatory; child `spmi` nodes or legacy compatible drive per-bus setup; v8 additionally maps `"chnl_map"` and per-bus `"chnl_owner"`.
- Dependencies/integration: plugs into `struct spmi_controller` callbacks from `drivers/spmi/spmi.c`, uses OF resource lookup, chained IRQ infrastructure, and version-specific register layouts through `pmic_arb_ver_ops`.
- Risks: many hardcoded layout formulas and ownership rules vary by arbiter version; wrong APID/PPID mapping or EE ownership causes denied writes or lost IRQs. Interrupt dispatch depends on cached mapping tables and bounds tracking via `min_apid`/`max_apid`, so bad translation can hide interrupts.
- Study notes: the key read/write flow is `*_fmt_*_cmd` -> `*_cmd_unlocked` -> `pmic_arb_wait_for_done`; the key init flow is `probe` -> version selection -> `spmi_pmic_arb_register_buses` -> per-bus `init_apid` -> IRQ domain setup.

## `sources/bpf-next/drivers/spmi/spmi.c`
- Purpose: generic Linux SPMI bus core. It defines controller/device lifecycles, bus matching, command wrappers, runtime PM around client probe/remove, and OF-based child enumeration.
- Important symbols: `spmi_controller_alloc/add/remove`, `spmi_device_alloc/add/remove`, public transfer helpers like `spmi_register_read`, `spmi_ext_register_writel`, and non-data commands like `spmi_command_reset`.
- Configuration/ABI: request validation is enforced here, e.g. 5-bit register reads, extended read/write length caps (`<=16` for 8-bit address, `<=8` for 16-bit address). Tracepoints in `trace/events/spmi.h` are emitted around all transfers.
- Dependencies/integration: controller drivers provide `ctrl->cmd/read_cmd/write_cmd`; OF children are instantiated from `reg = <usid SPMI_USID>` entries; client drivers register via `__spmi_driver_register`.
- Risks: the core trusts controller implementations for actual bus semantics; invalid controller objects are rejected only by type/callback checks. Device naming (`"%d-%02x"`) and matching behavior are stable interface details for driver binding and diagnostics.
- Study notes: read this alongside `include/linux/spmi.h`; this file is thin by design, with almost all hardware-specific behavior delegated to controller drivers such as `spmi-pmic-arb.c`.

## `sources/bpf-next/drivers/ssb/Kconfig`
- Purpose: Kconfig surface for Sonics Silicon Backplane support and its host/core subdrivers.
- Important symbols: top-level `SSB`, transport selectors `SSB_PCIHOST`, `SSB_PCMCIAHOST`, `SSB_SDIOHOST`, SoC mode `SSB_HOST_SOC`, internal helpers `SSB_SPROM`, `SSB_BLOCKIO`, `SSB_EMBEDDED`, and core drivers like `SSB_DRIVER_PCICORE`, `SSB_DRIVER_MIPS`, `SSB_DRIVER_GPIO`, `SSB_DRIVER_GIGE`.
- Dependency structure: host support is gated by bus availability (`PCI`, `PCMCIA`, `MMC`); embedded features require `SSB_DRIVER_MIPS`; GPIO IRQ-domain support is auto-selected only when embedded.
- Integration role: controls which objects in `drivers/ssb/Makefile` get linked and which code paths in files such as `driver_gpio.c`, `driver_pcicore.c`, and `embedded.c` are compiled.
- Risks: several options assume narrow hardware topologies, especially `SSB_EMBEDDED`, `SSB_PCICORE_HOSTMODE`, and MIPS-specific paths. Misconfiguration can compile code that expects unavailable bus plumbing or omit SPROM support needed by host drivers.
- Study notes: this menu explains the architecture split well: host transport, on-chip cores, and embedded-only platform glue are all separate toggles.

## `sources/bpf-next/drivers/ssb/Makefile`
- Purpose: build composition for the SSB subsystem.
- Important objects: core always includes `main.o`, `scan.o`, `driver_chipcommon.o`, `driver_chipcommon_pmu.o`; transport and optional core drivers are added via config-specific `ssb-$(CONFIG_...)` lines.
- Configuration mapping: `CONFIG_SSB` builds monolithic `ssb.o`; `CONFIG_SSB_DRIVER_MIPS`, `CONFIG_SSB_DRIVER_PCICORE`, `CONFIG_SSB_DRIVER_GPIO`, etc. directly control inclusion of their corresponding sources.
- Integration role: shows the static link-time architecture: bridge helpers (`b43_pci_bridge.o`, `bridge_pcmcia_80211.o`) are bundled into the SSB module rather than standalone modules.
- Risks: because many helpers are always linked once `CONFIG_SSB` is on, init/exit ordering inside `main.c` matters; optional objects may still expose symbols expected by embedded or host-specific code.
- Study notes: use this file to confirm whether a code path is conditionally compiled before tracing a call chain.

## `sources/bpf-next/drivers/ssb/b43_pci_bridge.c`
- Purpose: tiny PCI driver table used to attach older Broadcom 43xx wireless PCI devices to SSB PCI host registration.
- Important symbols: `b43_pci_bridge_tbl`, `b43_pci_bridge_driver`, `b43_pci_ssb_bridge_init/exit`.
- Dependencies/integration: depends on `ssb_pcihost_register/unregister` from private SSB code; registration is triggered from `ssb_modinit()` in `main.c`.
- ABI/binding details: the PCI device ID list is the only substantive content; `MODULE_DEVICE_TABLE(pci, ...)` exports it for modalias-based loading.
- Risks: device coverage is entirely hardcoded; one entry uses decimal `43222` instead of hex style, matching the same numeric device ID but easy to misread during review.
- Study notes: this is not a bridge implementation itself, only a compact way to reuse the generic PCI-host path for specific Broadcom WLAN PCI IDs.

## `sources/bpf-next/drivers/ssb/bridge_pcmcia_80211.c`
- Purpose: PCMCIA-to-SSB bridge for Broadcom 43xx cards.
- Important symbols: `ssb_host_pcmcia_tbl`, `ssb_host_pcmcia_probe/remove`, optional PM hooks, and `ssb_host_pcmcia_init/exit`.
- Dependencies/integration: allocates `struct ssb_bus`, requests/mapps PCMCIA window 2, enables the PCMCIA device, then calls `ssb_bus_pcmciabus_register`; init/exit are invoked from SSB core module init/exit rather than `module_pcmcia_driver`.
- Configuration role: built only under `CONFIG_SSB_PCMCIAHOST`.
- Risks: probe has multiple staged resource steps and manual unwind; IRQ presence is mandatory (`if (!dev->irq)` aborts). Registration failure after enabling the device must unwind correctly to avoid stale mappings.
- Study notes: useful as the reference host-transport entrypoint for non-PCI SSB discovery.

## `sources/bpf-next/drivers/ssb/driver_chipcommon.c`
- Purpose: driver for the SSB ChipCommon core, covering clock mode control, timing setup, watchdog, GPIO register access, and optional UART discovery.
- Important symbols: `ssb_chipcommon_init/suspend/resume`, `ssb_chipco_set_clockmode`, watchdog helpers, GPIO accessors (`ssb_chipco_gpio_*`), `ssb_chipco_serial_init`, and internal clock/power helpers like `chipco_powercontrol_init`.
- Dependencies/integration: relies on bus/chip metadata (`chip_id`, `chip_rev`, `bustype`), PMU helpers from `driver_chipcommon_pmu.c`, PCI XTAL control, and MIPS IRQ helpers for UART/watchdog paths.
- Hardware/config behavior: heavily revision- and capability-dependent (`SSB_CHIPCO_CAP_PMU`, `CAP_PCTL`, various PLL types). Some behavior only applies to embedded SoC buses.
- Risks: many magic timings and register layouts are chip/revision specific; unsupported newer revisions are often short-circuited rather than generalized. GPIO and clock APIs are exported and form a de facto internal subsystem ABI for other SSB files.
- Study notes: the initialization order matters: PMU init -> power control init -> fast clock mode -> delay calculation -> watchdog timing. This file is a central hub for embedded SSB behavior.

## `sources/bpf-next/drivers/ssb/driver_chipcommon_pmu.c`
- Purpose: PMU-specific support for ChipCommon, especially PLL programming, resource dependency setup, voltage control, and chip-specific control clock queries.
- Important symbols: `ssb_pmu_init`, `ssb_pmu_set_ldo_voltage`, `ssb_pmu_set_ldo_paref`, `ssb_pmu_get_alp_clock`, `ssb_pmu_get_cpu_clock`, `ssb_pmu_get_controlclock`, `ssb_pmu_spuravoid_pllupdate`, plus PMU0/PMU1 PLL tables.
- Dependencies/integration: called from `ssb_chipcommon_init`; uses chip IDs and PMU revision to select hand-built PLL/resource recipes. Some crystal frequency input is sourced from BCM47xx NVRAM.
- Configuration/ABI: only active when `SSB_CHIPCO_CAP_PMU` is set; several exported helpers are consumed by chipcommon and embedded/watchdog code.
- Risks: this is table-driven but still highly chip-specific. Unknown chip IDs emit errors and often return 0 clocks, which can cascade into bad timing elsewhere. PLL programming sequences include polling, delays, and power resource bit twiddling that are fragile to undocumented variants.
- Study notes: split the file mentally into four areas: low-level PLL/regctl I/O, PLL init tables, PMU resource tables, and exported clock/voltage helpers.

## `sources/bpf-next/drivers/ssb/driver_chipcommon_sflash.c`
- Purpose: ChipCommon serial flash detection and minimal platform-device preparation.
- Important symbols: static flash descriptor tables for ST/SST/Atmel parts, `ssb_sflash_cmd`, `ssb_sflash_init`, and global `ssb_sflash_dev`/`ssb_sflash_resource`.
- Dependencies/integration: called by `ssb_mips_flash_detect`; uses ChipCommon flash control/address/data registers to probe IDs, fills `bus->mipscore.sflash`, and prepares a platform device later registered from `main.c`.
- ABI/binding details: platform device name is `"ssb_sflash"` and the resource starts at `SSB_FLASH2`; device `platform_data` points at the discovered `struct ssb_sflash`.
- Risks: flash support is whitelist-based and limited; unsupported IDs return `-ENOTSUPP`. Global platform-device objects imply a singleton-ish design, which is simple but potentially awkward for multiple buses/instances.
- Study notes: this file detects hardware only; actual registration is deliberately deferred because early boot cannot safely allocate device-private state.

## `sources/bpf-next/drivers/ssb/driver_extif.c`
- Purpose: driver for the SSB EXTIF core, covering low-level register access, optional serial probing, timing setup, watchdog, and GPIO helpers.
- Important symbols: `ssb_extif_serial_init`, `ssb_extif_timing_init`, `ssb_extif_get_clockcontrol`, `ssb_extif_watchdog_timer_set*`, `ssb_extif_gpio_*`.
- Dependencies/integration: paired with `driver_gpio.c`, `driver_mipscore.c`, and `embedded.c`; serial init is only compiled with `CONFIG_SSB_SERIAL`.
- Hardware behavior: EXTIF exposes a smaller GPIO block and external UART/flash timing knobs compared with ChipCommon; timing registers are programmed from nanosecond-derived values in MIPS core init.
- Risks: UART probing temporarily `ioremap`s fixed external UART addresses and uses loopback register heuristics; that is inherently hardware-assumptive. GPIO operations are serialized with a local spinlock but not globally across other subsystems touching shared hardware.
- Study notes: EXTIF is the fallback control core when ChipCommon is absent; many SSB helpers branch on `ssb_chipco_available()` vs `ssb_extif_available()`.

## `sources/bpf-next/drivers/ssb/driver_gige.c`
- Purpose: SSB Gigabit Ethernet core driver that exposes an internal PCI bridge/controller view for the Broadcom GigE core.
- Important symbols: `ssb_gige_probe`, pseudo-PCI config accessors `ssb_gige_pci_read_config/write_config`, exported helpers `pdev_is_ssb_gige_core`, `ssb_gige_pcibios_plat_dev_init`, `ssb_gige_map_irq`.
- Dependencies/integration: registers as an SSB driver in `ssb_gige_init`; on probe it enables the SSB device, programs BAR0 through the internal config window, registers a `pci_controller`, and later integrates with `embedded.c` PCI fixup callbacks.
- ABI/hardware role: creates fixed IO and MMIO resources named `SSB_GIGE_IO_RES_NAME` and `SSB_GIGE_MEM_RES_NAME`; IRQ mapping is derived from the SSB MIPS IRQ plus offset 2.
- Risks: config space access assumes exactly one device/function on the synthetic bus; bridge setup is very hardware-specific. Write flush behavior is partially delegated to hardware and explicitly not IRQ-safe without manual reads.
- Study notes: this is a bridge-style driver, not a network driver. Follow how it feeds Linux PCI enumeration rather than netdev registration.

## `sources/bpf-next/drivers/ssb/driver_gpio.c`
- Purpose: GPIO provider for SSB systems, with implementations for both ChipCommon and EXTIF-backed GPIO blocks and optional IRQ-domain support.
- Important symbols: `ssb_gpio_init/unregister`, ChipCommon and EXTIF `gpio_chip` callbacks, and embedded-only IRQ-domain helpers such as `ssb_gpio_irq_chipco_domain_init` and `ssb_gpio_irq_extif_domain_init`.
- Configuration role: `CONFIG_SSB_DRIVER_GPIO` builds the driver; IRQ support depends on `CONFIG_SSB_EMBEDDED`; EXTIF support depends on `CONFIG_SSB_DRIVER_EXTIF`.
- Dependencies/integration: uses exported GPIO register helpers from chipcommon/extif drivers, Linux gpiolib, irqdomain APIs, and `ssb_mips_irq` for backing interrupt lines.
- Risks: IRQ support only works for SoC-style `SSB_BUSTYPE_SSB`; other buses return `-EINVAL` from `to_irq`. Both ChipCommon and EXTIF handlers use edge emulation by flipping polarity after each interrupt, so missed transitions are a possible hardware-sensitive concern.
- Study notes: the file is structurally split into shared glue, ChipCommon backend, EXTIF backend, then top-level selection in `ssb_gpio_init()`.

## `sources/bpf-next/drivers/ssb/driver_mipscore.c`
- Purpose: Broadcom MIPS core support for IRQ routing, serial-port discovery, flash detection, and CPU clock derivation.
- Important symbols: `ssb_mips_irq`, `set_irq`, `ssb_cpu_clock`, `ssb_mipscore_init`, `ssb_mips_flash_detect`, and global flash platform-device descriptors `ssb_pflash_dev`/`ssb_pflash_resource`.
- Dependencies/integration: depends on ChipCommon or EXTIF for timing, serial, and flash details; uses `ssb_calc_clock_rate`, PMU clock helpers, and BCM47xx NVRAM initialization when present.
- Hardware behavior: maps SSB backplane IRQ flags onto MIPS IRQ lines 2-6, preferring dedicated lines for PCI/Ethernet/WLAN/USB cores. Flash detection distinguishes serial vs parallel flash based on ChipCommon capabilities.
- Risks: IRQ reassignment recursively evicts existing owners (`set_irq(olddev, 0)`), so understanding final routing requires tracing the full bus scan order. Global flash platform-device instances again imply shared singleton registration style.
- Study notes: this file is the embedded-policy layer for SSB buses: it decides practical IRQ allocation, serial exposure, and flash topology after lower-level core discovery.

## `sources/bpf-next/drivers/ssb/driver_pcicore.c`
- Purpose: Broadcom PCI/PCIe core driver, handling both client mode and optional host-mode operation for external PCI behind an SSB PCI core.
- Important symbols: `ssb_pcicore_init`, host-mode config-space accessors, `ssb_pcicore_plat_dev_init`, `ssb_pcicore_pcibios_map_irq`, PCIe MDIO helpers, and `ssb_pcicore_dev_irqvecs_enable`.
- Configuration role: host-mode code is compiled only with `CONFIG_SSB_PCICORE_HOSTMODE`; general PCI-core support is under `CONFIG_SSB_DRIVER_PCICORE`.
- Dependencies/integration: uses SSB core register access, Linux PCI controller registration, GPIO helpers for CardBus reset, and MIPS IRQ routing. `embedded.c` calls its platform IRQ mapping/fixup helpers.
- Risks: host-mode implementation is explicitly MIPS-specific (`get_dbe`, `set_io_port_base`, physical `ioremap` of config windows). Numerous revision-specific PCIe/SerDes workarounds are hardcoded and only partially documented in comments.
- Study notes: separate the file into three domains: host-mode bridge logic, workaround logic, and generic/client-mode init. `ssb_pcicore_dev_irqvecs_enable()` is the runtime hook that enables interrupt routing for downstream SSB devices on PCI hosts.

## `sources/bpf-next/drivers/ssb/embedded.c`
- Purpose: embedded/SoC-oriented glue for watchdog registration, generic GPIO wrappers, and PCI BIOS fixup/IRQ mapping delegation across SSB buses.
- Important symbols: `ssb_watchdog_timer_set`, `ssb_watchdog_register`, exported `ssb_gpio_*` wrappers, `ssb_pcibios_plat_dev_init`, and `ssb_pcibios_map_irq`.
- Dependencies/integration: wraps ChipCommon or EXTIF implementations under one bus-level API; for GigE it iterates all buses via `ssb_for_each_bus_call` and delegates to `driver_gige.c`.
- Configuration role: watchdog paths require an available chipcommon/extif core; GigE fixups are compiled only with `CONFIG_SSB_DRIVER_GIGE`.
- Risks: many helpers silently choose one backend or warn if neither exists; behavior is bus-global and lock-based, so misuse outside embedded SoC assumptions may be surprising.
- Study notes: this file is thin but important because it exposes the exported platform-facing helpers used outside the SSB driver cluster.

## `sources/bpf-next/drivers/ssb/host_soc.c`
- Purpose: bus operations for directly memory-mapped SSB-on-SoC deployments and retrieval of board/SPROM invariants from BCM47xx NVRAM.
- Important symbols: `ssb_host_soc_ops`, optional block I/O helpers, and `ssb_host_soc_get_invariants`.
- Dependencies/integration: used by `ssb_bus_host_soc_register` in `main.c`; direct MMIO offsets are computed as `core_index * SSB_CORE_SIZE + register offset`. NVRAM provides board vendor/type and CardBus-slot hints, while SPROM content is filled via fallback.
- Configuration role: host ops are only used with `CONFIG_SSB_HOST_SOC`; block read/write depends on `CONFIG_SSB_BLOCKIO`.
- Risks: invariant parsing is best-effort and tolerates malformed NVRAM strings by warning and falling back. MMIO access has no transport indirection beyond direct read/write helpers, so wrong base address is catastrophic.
- Study notes: this is the cleanest view of the generic `ssb_bus_ops` contract because it lacks PCI core switching complexity.

## `sources/bpf-next/drivers/ssb/main.c`
- Purpose: central SSB subsystem core. It owns bus registration, device enumeration/registration, suspend/resume glue, early-boot attach deferral, power management helpers, and exported common utilities like clock calculation and DMA translation.
- Important symbols: `ssb_bus_register`, `ssb_bus_unregister`, `ssb_devices_register`, `ssb_attach_queued_buses`, `__ssb_driver_register`, `ssb_device_enable/disable`, `ssb_bus_powerup/may_powerdown`, `ssb_clockspeed`, `ssb_calc_clock_rate`.
- Configuration/integration: supports PCI, PCMCIA, SDIO, and direct SoC hosts; queues buses during early boot until `fs_initcall(ssb_modinit)` can safely attach them; initializes bridge helpers and optional subdrivers (`b43_pci_bridge`, PCMCIA host, GigE).
- Dependencies: coordinates nearly every other SSB source file. Bus transport init comes from `pci.c`/PCMCIA/SDIO/host_soc code; system-core init uses chipcommon/extif/mipscore; driver binding uses its own `ssb_bustype`.
- Risks: early-boot attach queue and global bus lists are subtle; failures during queued attach can drop later buses. Device registration intentionally skips system cores, so understanding which cores appear as Linux devices requires reading the exclusion switch in `ssb_devices_register`.
- Study notes: this is the architectural anchor file. For study, trace one registration path (`ssb_bus_*_register` -> `ssb_bus_register` -> scan/init/invariants -> queue/attach -> device register) and one core lifecycle path (`ssb_device_enable/disable`).

## `sources/bpf-next/drivers/ssb/pci.c`
- Purpose: PCI-host transport implementation for SSB, including BAR0 core switching, XTAL/PLL power control via PCI config GPIOs, SPROM read/write/parsing, and PCI-backed `ssb_bus_ops`.
- Important symbols: `ssb_pci_switch_coreidx`, `ssb_pci_xtal`, `ssb_pci_get_invariants`, `ssb_pci_ops`, SPROM CRC/parsing helpers, and sysfs attribute `ssb_sprom`.
- Dependencies/integration: used when `bus->bustype == SSB_BUSTYPE_PCI`; supplies invariants to `main.c`, backs MMIO access for all SSB device reads/writes on PCI, and exposes admin SPROM read/write through the parent PCI device.
- ABI/configuration details: supports SPROM revisions 1/2/3, 4/5, and 8 with explicit extraction code into `struct ssb_sprom`; fallback platform SPROM is attempted if on-device CRC checks fail.
- Risks: SPROM extraction is a large hand-decoder of packed fields and revisions; mistakes here corrupt board calibration data. Core access depends on correct BAR0 window switching plus `bus->mapped_device` cache coherence. Power assertions return all-ones reads when the bus is unexpectedly down.
- Study notes: split study into two halves: transport MMIO mechanics and SPROM decoding. The SPROM section is one of the more ABI-sensitive parts of SSB because it translates raw NVRAM layout into runtime calibration structures.
