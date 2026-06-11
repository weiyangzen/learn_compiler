## `sources/bpf-next/drivers/pmdomain/sunxi/sun50i-h6-prcm-ppu.c`
Purpose: MMIO-backed genpd provider for a small set of Allwinner H6/H616 PRCM power rails, especially GPU. Important symbols: `sun50i_h6_ppu_desc`, `sun50i_h6_ppu_data`, `FLAG_PPU_ALWAYS_ON`, `FLAG_PPU_NEGATED`, and `sun50i_h6_ppu_power_status()` which XORs the hardware bit with `negated` to normalize on/off semantics. Dependencies/integration: platform DT match data selects H6 vs H616 domain tables, `pm_genpd_init()` publishes onecell domains, and register offsets are rebased from the full PRCM block via `PD_H6_PPU_OFFSET`. Risks/study notes: power transitions are blind `readl`/`writel` updates with no completion poll despite `iopoll.h` being included, so hardware failures/timeouts are not surfaced.

## `sources/bpf-next/drivers/pmdomain/sunxi/sun55i-pck600.c`
Purpose: generic PM-domain driver for Allwinner blocks that look like Arm PCK-600 / PPU instances. Important symbols: `sunxi_pck600_desc` captures per-SoC domain names, delay register offsets, default delay values, and whether reset control is required; `sunxi_pck600_pd_set_power()` writes `PPU_PWPR` then polls `PPU_PWSR` until `PPU_PWR_STATUS` reaches `PPU_POWER_MODE_ON/OFF`. Dependencies/integration: each domain occupies a `PPU_REG_SIZE` stride, setup writes device/logic/off2on delays before `pm_genpd_init()`, and DT compatibles select A523 or A733 domain layouts. Risks/study notes: initial state is hardcoded as “on” in `pm_genpd_init(..., false)`, which may diverge from real hardware state; there is no provider removal path in this file.

## `sources/bpf-next/drivers/pmdomain/tegra/Kconfig`
Purpose: Kconfig gate for Tegra BPMP-backed powergates. It is a `def_bool y` symbol that only exists when both `PM_GENERIC_DOMAINS` and `TEGRA_BPMP` are enabled, so the feature is effectively auto-selected rather than user-configured. Integration role: feeds `drivers/pmdomain/tegra/Makefile`.

## `sources/bpf-next/drivers/pmdomain/tegra/Makefile`
Purpose: build glue for Tegra pmdomain support. It compiles `powergate-bpmp.o` when `CONFIG_SOC_TEGRA_POWERGATE_BPMP` is true. Integration role: single-object backend for the Tegra directory.

## `sources/bpf-next/drivers/pmdomain/tegra/powergate-bpmp.c`
Purpose: runtime discovery and registration of Tegra power domains exposed through the BPMP firmware MRQ_PG ABI. Important symbols: `tegra_bpmp_powergate_{set,get}_state()`, `tegra_bpmp_powergate_get_max_id()`, `tegra_bpmp_powergate_get_name()`, `tegra_powergate_add()`, and `tegra_powergate_xlate()` which maps DT args by BPMP powergate ID instead of array index. Dependencies/integration: relies on `soc/tegra/bpmp.h` and `bpmp-abi.h`, populates `bpmp->genpd`, and is entered through `tegra_bpmp_init_powergates()`. Risks/study notes: `tegra_bpmp_powergate_get_state()` collapses transport failures to `PG_STATE_OFF`, so initialization can misclassify a powered domain as off; names are heap-duplicated and explicitly freed on remove.

## `sources/bpf-next/drivers/pmdomain/thead/Kconfig`
Purpose: user-visible tristate for TH1520 PM domains. Dependencies: requires `TH1520_AON_PROTOCOL` and selects `REGMAP_MMIO` plus `AUXILIARY_BUS`. Integration role: enables the AON-firmware-backed domain controller and its auxiliary children.

## `sources/bpf-next/drivers/pmdomain/thead/Makefile`
Purpose: build glue for TH1520 PM domains. It emits `th1520-pm-domains.o` under `CONFIG_TH1520_PM_DOMAINS`. Integration role: single driver object.

## `sources/bpf-next/drivers/pmdomain/thead/th1520-pm-domains.c`
Purpose: TH1520 generic PM-domain provider implemented over the T-HEAD AON firmware channel. Important symbols: static `th1520_pd_ranges[]` with firmware resource IDs and the hard-disabled AUDIO domain, `th1520_pd_power_on/off()`, `th1520_pd_xlate()` matching on firmware resource number, and `th1520_pd_pwrseq_gpu_init()` / `th1520_pd_reboot_init()` which spawn auxiliary devices. Dependencies/integration: depends on `thead,th1520-aon` firmware helpers and DT power-domain bindings, powers all non-disabled domains off during probe, then registers a onecell provider. Risks/study notes: the forced `th1520_pd_init_all_off()` policy can surprise consumers if firmware/bootloader expected a domain to stay up; the AUDIO exclusion is a deliberate firmware workaround and should be treated as platform knowledge, not generic logic.

## `sources/bpf-next/drivers/pmdomain/ti/Kconfig`
Purpose: TI power-management Kconfig aggregation. `OMAP2PLUS_PRM` is an internal bool for OMAP PRM support, while `TI_SCI_PM_DOMAINS` is a user-visible tristate depending on `TI_SCI_PROTOCOL` and selecting genpd support when PM is enabled. Integration role: routes builds to either the legacy OMAP PRM path or the TI SCI firmware path.

## `sources/bpf-next/drivers/pmdomain/ti/Makefile`
Purpose: build glue for TI power-domain drivers. It always builds `omap_prm.o` with `CONFIG_OMAP2PLUS_PRM` and conditionally builds `ti_sci_pm_domains.o` with `CONFIG_TI_SCI_PM_DOMAINS`. Integration role: parallel support for hardware-register and firmware-mediated TI PM control.

## `sources/bpf-next/drivers/pmdomain/ti/omap_prm.c`
Purpose: large OMAP/DRA/AMx PRM driver combining genpd power-state control and reset-controller support. Important symbols: SoC-specific `omap_prm_data[]` tables, capability maps like `omap_prm_all`/`omap_prm_nooff`, domain hooks `omap_prm_domain_power_on/off()`, attach logic that conditionally adds `pm_clk` for `simple-pm-bus`, and reset ops around `omap_reset_{assert,deassert,status}()`. Dependencies/integration: probe chooses one table entry by MMIO base address, optionally registers a simple genpd provider when `#power-domain-cells` exists, and separately registers reset lines from `rstmap` using TI platform `clkdm_*` callbacks. Risks/study notes: `omap_prm_domain_power_off()` logs transition timeout but still returns `0`, masking failures; `omap_prm_domain_init()` does an `of_node_put(dev->of_node)` on a live node pointer, which is unusual ownership-wise and worth checking against caller expectations.

## `sources/bpf-next/drivers/pmdomain/ti/ti_sci_pm_domains.c`
Purpose: generic PM-domain provider built on TI SCI device get/put operations rather than direct registers. Important symbols: `ti_sci_genpd_provider`, `ti_sci_pm_domain`, `ti_sci_pd_power_on/off()`, suspend helper `ti_sci_pd_suspend()` for latency/wakeup constraints, and `ti_sci_pm_domain_probe()` which scans the entire DT for `power-domains` references targeting this provider. Dependencies/integration: requires `ti_sci_protocol`, publishes onecell domains with names like `pd:<idx>`, and optionally uses PM constraint ops if firmware exposes them. Risks/study notes: `ti_sci_pd_xlate()` accepts 1- or 2-cell specs but unconditionally assigns `exclusive = genpdspec->args[1]`, so 1-cell consumers can read garbage; domain enumeration is demand-driven by DT references, not by an authoritative firmware list.

## `sources/bpf-next/drivers/pmdomain/xilinx/Kconfig`
Purpose: user-visible bool for ZynqMP PM domains. Dependencies: `PM` and `ZYNQMP_FIRMWARE`; it also selects `PM_GENERIC_DOMAINS`. Integration role: enables the firmware-backed genpd layer on ZynqMP.

## `sources/bpf-next/drivers/pmdomain/xilinx/Makefile`
Purpose: build glue for ZynqMP PM domains. It compiles `zynqmp-pm-domains.o` when `CONFIG_ZYNQMP_PM_DOMAINS` is enabled. Integration role: single backend object.

## `sources/bpf-next/drivers/pmdomain/xilinx/zynqmp-pm-domains.c`
Purpose: preallocates up to 100 generic PM domains and lazily binds DT node IDs to them using ZynqMP firmware request/set-requirement APIs. Important symbols: `zynqmp_pm_domain`, `zynqmp_gpd_attach_dev()/detach_dev()` for first-user request/release, `zynqmp_gpd_power_on/off()` for capability changes, and `zynqmp_gpd_xlate()` which dynamically assigns unseen node IDs into empty slots. Dependencies/integration: consumes `xlnx-zynqmp` firmware helpers and registers the provider on the parent firmware node, not the platform device node itself. Risks/study notes: probe ignores the return value of `of_genpd_add_provider_onecell()`, cleanup only removes the provider, and the xlate-time mutation model plus fixed `ZYNQMP_NUM_DOMAINS` cap makes the mapping stateful and somewhat opaque.

## `sources/bpf-next/drivers/pnp/Kconfig`
Purpose: top-level Plug and Play menu and protocol fan-out. Important config: `PNP` depends on `HAS_IOMEM` plus `ISA || ACPI`; `PNP_DEBUG_MESSAGES` controls whether debug logging code exists at all; subprotocol Kconfigs for ISA PnP, PNPBIOS, and PNPACPI are sourced only when `PNP` is enabled. Integration role: root switch for the entire PnP subsystem.

## `sources/bpf-next/drivers/pnp/Makefile`
Purpose: object list for the core PnP subsystem. Important build ordering: `system.o` is deliberately appended after `pnpacpi/` and `pnpbios/` with a comment explaining `pnp_system_init` ordering. Integration role: always builds the core archive and conditionally recurses into protocol subdirectories.

## `sources/bpf-next/drivers/pnp/base.h`
Purpose: private header shared by PnP core, protocols, parsers, and fixups. Important symbols: internal globals (`pnp_lock`, `pnp_bus_type`), option/resource structs (`pnp_option`, `pnp_resource`, `pnp_port/irq/dma/mem`), dependent-set flag packing helpers, and registration/check/add APIs used across the subsystem. Dependencies/integration: this is the interface layer between protocol-specific parsers and the generic resource manager. Risks/study notes: dependent-set metadata is densely packed into `flags`, so any out-of-tree code mutating raw bits must preserve `PNP_OPTION_*` layout.

## `sources/bpf-next/drivers/pnp/card.c`
Purpose: support for multi-function PnP cards and card drivers that acquire logical subdevices through a `pnp_card_link`. Important symbols: `match_card()`, `card_probe()`, `pnp_alloc_card()`, `pnp_add_card()`, `pnp_request_card_device()`, and the suspend/resume wrappers that translate from device-level to card-driver callbacks. Dependencies/integration: builds on generic `pnp_dev` registration and `pnp_bus_type.probe()` to bind per-card logical devices only after the whole card is registered. Risks/study notes: `card_probe()` reports many failures as “0” rather than a propagated error, so callers cannot distinguish no-match from failed attach; driver remove handling relies on swapping `drv->link.remove` between two helper functions.

## `sources/bpf-next/drivers/pnp/core.c`
Purpose: core allocation/registration path for PnP protocols and devices. Important symbols: `pnp_register_protocol()`, `pnp_alloc_dev()`, `__pnp_add_device()`, `pnp_add_device()`, global lists `pnp_protocols`/`pnp_global`, and debug module parameter `pnp_debug`. Dependencies/integration: initializes the `pnp` bus via `subsys_initcall`, sets protocol/device names, and exposes platform-device discovery state through `pnp_platform_devices`. Risks/study notes: protocol number assignment scans existing entries in a slightly nonobvious way; resource/options/id teardown is centralized in the device release callback, so ownership bugs show up late.

## `sources/bpf-next/drivers/pnp/driver.c`
Purpose: bus matching, probing, removal, suspend/resume, and ID matching for the PnP bus. Important symbols: `compare_pnp_id()` with `X` wildcards and `ANYDEVS`, `pnp_device_probe()` auto-activating or disabling resources based on driver flags, `pnp_bus_type`, and `pnp_register_driver()`. Dependencies/integration: sits between generic driver-core events and protocol operations like `pnp_activate_dev()`, `pnp_stop_dev()`, and protocol suspend/resume. Risks/study notes: wildcard matching only applies to the last four characters after the vendor prefix; failed probe after activation does not explicitly roll back resource programming beyond detaching the PnP device.

## `sources/bpf-next/drivers/pnp/interface.c`
Purpose: sysfs-style user interface for viewing and editing PnP device resources and options. Important symbols: the `resources`, `options`, and `id` attributes; `resources_store()` command parser supporting `disable`, `activate`, `auto`, `fill`, `get`, and `set io/mem/irq/dma/bus`; and formatting helpers for each resource type. Dependencies/integration: uses `pnp_res_mutex`, the generic add/init/auto-config helpers, and protocol `get()` when the user writes `get`. Risks/study notes: the write parser is deliberately loose and string-based, so malformed input tends to be partially interpreted rather than strongly rejected.

## `sources/bpf-next/drivers/pnp/isapnp/Kconfig`
Purpose: config gate for ISA Plug and Play support. Dependencies: `ISA` or `HAS_IOPORT && COMPILE_TEST`. Integration role: enables the legacy hardware enumeration/configuration path and points users at `Documentation/userspace-api/isapnp.rst`.

## `sources/bpf-next/drivers/pnp/isapnp/Makefile`
Purpose: build glue for ISA PnP. It always builds `core.o` and `compat.o`, and adds `proc.o` only with `CONFIG_PROC_FS`. Integration role: separate protocol implementation under the main PnP subsystem.

## `sources/bpf-next/drivers/pnp/isapnp/compat.c`
Purpose: compatibility shim for older ISA PnP APIs. Important symbols: `pnp_convert_id()` translating vendor/function numbers to 7-character IDs and `pnp_find_dev()` searching global or per-card device lists. Dependencies/integration: exported for legacy drivers including `linux/isapnp.h`. Risks/study notes: this file is intentionally adapter code, so it preserves old lookup behavior rather than enforcing newer abstractions.

## `sources/bpf-next/drivers/pnp/isapnp/core.c`
Purpose: full low-level ISA PnP discovery and configuration engine using raw I/O ports and serial resource-tag parsing. Important symbols: isolation helpers (`isapnp_key`, `isapnp_isolate`, `isapnp_next_rdp`), parsers for logical-device/resource tags, config accessors for activate/deactivate and register reads/writes, and protocol callbacks `isapnp_get_resources()/set_resources()/disable_resources()`. Dependencies/integration: registers `isapnp_protocol`, builds `pnp_card`/`pnp_dev` objects from the card resource map, and initializes at `device_initcall`. Risks/study notes: timing-sensitive port sequences and RDP selection are hardware-fragile by design; `isapnp_set_resources()` explicitly notes 32-bit memory resources are not handled correctly.

## `sources/bpf-next/drivers/pnp/isapnp/proc.c`
Purpose: procfs exposure of raw ISA PnP configuration bytes per logical device. Important symbols: `isapnp_proc_bus_read()` reading 256 bytes through `isapnp_read_byte()` within `isapnp_cfg_begin/end()`, and directory layout under `/proc/bus/isapnp/<card>/<dev>`. Dependencies/integration: only built with `CONFIG_PROC_FS` and attached after device enumeration. Risks/study notes: this is raw hardware inspection, not a stable abstract interface; concurrent reads still touch live configuration state.

## `sources/bpf-next/drivers/pnp/manager.c`
Purpose: generic PnP resource assignment, activation, and disable logic. Important symbols: `pnp_assign_{port,mem,irq,dma}()`, `pnp_assign_resources()` over independent/dependent option sets, `pnp_auto_config_dev()`, and the protocol-facing `pnp_start_dev()/pnp_stop_dev()/pnp_activate_dev()/pnp_disable_dev()`. Dependencies/integration: relies on protocol capability flags plus `pnp_check_*` conflict checks and resource-list helpers. Risks/study notes: IRQ/DMA selection heuristics are fixed-priority tables tuned for classic PC assumptions; auto-assignment only removes `IORESOURCE_AUTO` entries on failure, so caller-visible state can still reflect previous manual resources.

## `sources/bpf-next/drivers/pnp/pnpacpi/Kconfig`
Purpose: internal bool enabling the ACPI-backed PnP protocol. Default is `(PNP && ACPI)`, so systems with ACPI typically get this path automatically. Integration role: primary modern platform-enumeration backend for PnP.

## `sources/bpf-next/drivers/pnp/pnpacpi/Makefile`
Purpose: build glue for the ACPI PnP backend. It always builds `core.o` and `rsparser.o` into `pnp.o`. Integration role: protocol plus ACPI resource translation logic.

## `sources/bpf-next/drivers/pnp/pnpacpi/core.c`
Purpose: ACPI protocol adapter that turns ACPI devices with valid PNP IDs into `pnp_dev` instances and maps `_CRS/_PRS/_SRS/_DIS` plus ACPI power methods onto PnP operations. Important symbols: `pnpacpi_protocol`, `pnpacpi_add_device()`, `pnpacpi_get_resources()/set_resources()/disable_resources()`, and optional wake/suspend helpers behind `CONFIG_ACPI_SLEEP`. Dependencies/integration: uses ACPI companions, enumerates via `acpi_get_devices()`, sets `pnp_platform_devices = 1`, and increments a private `num` index for device numbering. Risks/study notes: only devices with `_CRS` are surfaced; if `_SRS` is missing, the device can be visible and readable but not actually configurable.

## `sources/bpf-next/drivers/pnp/pnpacpi/pnpacpi.h`
Purpose: local header for the ACPI PnP backend. It declares the parser and encoder entry points used by `core.c`: allocated-resource parsing, option parsing, resource-template building, and resource encoding. Integration role: boundary between policy (`core.c`) and ACPI resource translation (`rsparser.c`).

## `sources/bpf-next/drivers/pnp/pnpacpi/rsparser.c`
Purpose: translates ACPI resource descriptors into PnP resource/option lists and encodes chosen PnP resources back into ACPI `_SRS` templates. Important symbols: `pnpacpi_allocated_resource()`, `pnpacpi_parse_resource_option_data()`, `pnpacpi_build_resource_template()`, and the per-type encode helpers for IRQ/DMA/IO/memory; it also special-cases HP vendor CCSR descriptors and GPIO interrupt resources. Dependencies/integration: depends on ACPI helper APIs, `pcibios_penalize_isa_irq()`, and the PnP add/register helpers. Risks/study notes: if a `_CRS` interrupt descriptor contains multiple interrupts, the file clears `PNP_WRITE` because the encoder only supports one interrupt per descriptor; parse coverage is broader than encode coverage.

## `sources/bpf-next/drivers/pnp/pnpbios/Kconfig`
Purpose: user-visible configuration for the legacy x86 PnP BIOS backend plus an optional procfs interface. Dependencies: `ISA && X86_32` for the backend, and `PROC_FS` for the proc interface. Integration role: fallback/legacy firmware path, with help text explicitly warning that ACPI should supersede it.

## `sources/bpf-next/drivers/pnp/pnpbios/Makefile`
Purpose: build glue for the PnP BIOS backend. It compiles `core.o`, `bioscalls.o`, and `rsparser.o`, with optional `proc.o` under `CONFIG_PNPBIOS_PROC_FS`. Integration role: separates BIOS transport, policy, parsing, and proc exposure.

## `sources/bpf-next/drivers/pnp/pnpbios/bioscalls.c`
Purpose: architecture-specific trampoline layer for invoking 16-bit protected-mode PnP BIOS services from 32-bit kernel code. Important symbols: the hand-written `pnp_bios_callfunc` assembly stub, `call_pnp_bios()`, per-service wrappers like `pnp_bios_get_dev_node()` and `pnp_bios_read_escd()`, and `pnpbios_calls_init()` which programs GDT descriptors for each CPU. Dependencies/integration: tightly bound to x86 segment descriptors, BIOS install-structure fields, and the higher-level `pnpbios` backend. Risks/study notes: the file openly treats some BIOSes as fatal/unsafe via `pnp_bios_is_utter_crap`; failures here are firmware/runtime integrity problems, not ordinary driver errors.

## `sources/bpf-next/drivers/pnp/pnpbios/core.c`
Purpose: high-level PnP BIOS protocol driver plus docking monitor. Important symbols: BIOS install-structure probe `pnpbios_probe_system()`, device-list construction `build_devlist()`, dynamic-node protocol callbacks, `pnp_dock_thread()` polling docking status, and the ACPI-based disable logic in `pnpbios_init()`. Dependencies/integration: consumes low-level BIOS calls and parser helpers, registers `pnpbios_protocol`, optionally starts procfs, and launches a kernel thread that calls `/sbin/pnpbios` for dock/undock events. Risks/study notes: this path is intentionally disabled when PNP ACPI is active; docking policy is delegated to a userspace helper, which is legacy and weakly integrated with modern driver-core eventing.

## `sources/bpf-next/drivers/pnp/pnpbios/pnpbios.h`
Purpose: shared local ABI for the PnP BIOS backend. Important content: BIOS status codes, dock/event/message enums, node/install structs, dynamic/static mode flags, and inter-file prototypes for BIOS calls, parsing, and proc helpers. Integration role: common contract across `bioscalls.c`, `core.c`, `proc.c`, and `rsparser.c`.

## `sources/bpf-next/drivers/pnp/pnpbios/proc.c`
Purpose: procfs interface for raw BIOS-node access, ESCD dumps, config info, and legacy resource blobs. Important symbols: `pnpbios_proc_show()/write()` for current or boot configuration streams, `pnp_devices_proc_show()`, `escd_proc_show()`, and `pnpbios_interface_attach_device()` which creates per-node files under `/proc/bus/pnp` and `/proc/bus/pnp/boot`. Dependencies/integration: directly calls BIOS services and is only present when `CONFIG_PNPBIOS_PROC_FS` is enabled. Risks/study notes: writes bypass most normal driver bookkeeping and send raw node data back to the BIOS, so this is intentionally a sharp debugging/configuration tool.

## `sources/bpf-next/drivers/pnp/pnpbios/rsparser.c`
Purpose: parser and encoder for the PnP BIOS resource data-stream format. Important symbols: allocated-resource parsing (`pnpbios_parse_allocated_resource_data()`), option parsing (`pnpbios_parse_resource_option_data()`), compatible-ID parsing, and write-back encoding helpers for allocated resources only. Dependencies/integration: feeds `pnpbios_parse_data_stream()`, `pnpbios_read_resources_from_node()`, and `pnpbios_write_resources_to_node()` used by the core backend. Risks/study notes: the code relies on byte-stream tag lengths and several direct byte-to-integer reconstructions, so malformed firmware data can misparse badly; write-back does not attempt to re-encode option/ID sections.

## `sources/bpf-next/drivers/pnp/quirks.c`
Purpose: post-parse fixup layer for broken or incomplete PnP firmware descriptions. Important symbols: device-specific fixup helpers for AWE32, CMI8330, SoundBlaster, AD1815/AZT, plus system-level overlap fixups for PCI BARs, AMD MMCONFIG, and Intel MCH ranges; `pnp_fixups[]` drives dispatch through `pnp_fixup_device()`. Dependencies/integration: mutates option/resource lists after protocol parsing but before normal device use. Risks/study notes: these fixups silently alter allocation semantics based on ID matching, so they are high leverage and should be read alongside the affected device IDs when debugging unexpected resource layouts.
