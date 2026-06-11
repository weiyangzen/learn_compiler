## `sources/bpf-next/arch/powerpc/sysdev/fsl_rmu.c`
- Purpose: Freescale RapidIO RMU support for MPC85xx/MPC86xx: outbound/inbound message mailboxes, doorbells, and port-write handling, plus RMU setup from device tree.
- Key symbols/config: register layout structs (`rio_msg_regs`, `rio_dbell_regs`, `rio_pw_regs`), DMA ring structs (`rio_msg_tx_ring`, `rio_msg_rx_ring`), interrupt handlers (`fsl_rio_tx_handler`, `fsl_rio_rx_handler`, `fsl_rio_dbell_handler`, `fsl_rio_port_write_handler`), init/open/close APIs, many status/mask constants, and `GET_RMM_HANDLE()` indirection through `rio_priv`.
- Dependencies/integration/risks: depends heavily on `fsl_rio.h`, DT IRQ/reg parsing, DMA API, workqueues, kfifo, and external globals/macros such as `rio_regs_win`, `rmu_regs_win`, `dbell`, and `pw`; visible code shows tight global coupling, minimal recovery (`msg_unit_error_handler()` only clears bits), partial queue draining comments (`XXX`), and some clean-up asymmetry (e.g. mailbox close frees descriptor/ring state but not all TX buffers here).

## `sources/bpf-next/arch/powerpc/sysdev/fsl_soc.c`
- Purpose: generic Freescale SoC helpers for IMMR base lookup, system/bus/BRG/baud frequency discovery, reset control registration, DIU ops export, and hypervisor restart/halt hooks.
- Key symbols/config: cached globals `immrbase`, `sysfreq`, `brgfreq`, `fs_baudrate`; DT lookups via `of_find_node_by_type/compatible`; `setup_rstcr()` gated by `CONFIG_FSL_SOC_BOOKE || CONFIG_PPC_86xx`; `fsl_hv_restart()`/`fsl_hv_halt()` gated by `CONFIG_EPAPR_PARAVIRT`.
- Dependencies/integration/risks: integrates platform code with DT and restart notifier infrastructure; relies on hardcoded node names/properties and a fixed `rstcr` offset (`+ 0xb0`); cache-once helpers never refresh if firmware data changes.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_soc.h`
- Purpose: public Freescale SoC header exporting clock/base helpers, DIU callback ABI, and hypervisor power-control entry points.
- Key symbols/config: conditional `get_brgfreq()`/`get_baudrate()` declarations or `-1` stubs depending on `CONFIG_CPM || CONFIG_QUICC_ENGINE`; `enum fsl_diu_monitor_port`; `struct platform_diu_data_ops`.
- Dependencies/integration/risks: this is a small ABI surface for other PowerPC platform code; the stubbed helpers make “feature absent” indistinguishable from a real `0xffffffff` value unless callers check config expectations.

## `sources/bpf-next/arch/powerpc/sysdev/ge/Makefile`
- Purpose: build wiring for GE-specific sysdev code.
- Key symbols/config: `obj-$(CONFIG_GE_FPGA) += ge_pic.o`.
- Dependencies/integration/risks: only `ge_pic.c` participates, and only when `CONFIG_GE_FPGA` is enabled.

## `sources/bpf-next/arch/powerpc/sysdev/ge/ge_pic.c`
- Purpose: chained interrupt-controller driver for a GE FPGA PIC exposing 32 interrupt lines behind a parent interrupt.
- Key symbols/config: register offsets (`GEF_PIC_INTR_STATUS`, `GEF_PIC_INTR_MASK`, `GEF_PIC_MCP_MASK`), `gef_pic_chip`, irq-domain ops (`gef_pic_host_map/xlate`), cascade handler `gef_pic_cascade()`, source selection in `gef_pic_get_irq()`.
- Dependencies/integration/risks: depends on OF mapping/IRQ parsing and generic irqdomain/chained-IRQ APIs; only CPU0 mask registers are used in mask/unmask paths, ack is effectively “mask only”, and init has little failure handling for `of_iomap()`/domain creation beyond early return.

## `sources/bpf-next/arch/powerpc/sysdev/ge/ge_pic.h`
- Purpose: minimal GE PIC interface header.
- Key symbols/config: `gef_pic_get_irq()` and `gef_pic_init(struct device_node *)`.
- Dependencies/integration/risks: tiny surface; callers must provide DT node and parent cascade setup context.

## `sources/bpf-next/arch/powerpc/sysdev/grackle.c`
- Purpose: setup for MPC106 “Grackle” PCI host bridge, extracted from older PowerMac PCI code.
- Key symbols/config: `GRACKLE_CFA()` config-address encoding, `grackle_set_loop_snoop()`, `setup_grackle()`, compat quirks for `"PowerMac1,1"` and `"AAPL,PowerBook1998"`.
- Dependencies/integration/risks: builds on `setup_indirect_pci()`; uses hardcoded config/data MMIO addresses and machine-compatibility strings, so platform matching is the main behavior switch.

## `sources/bpf-next/arch/powerpc/sysdev/i8259.c`
- Purpose: legacy dual-8259 interrupt controller support, including initialization, polling/intack-based IRQ fetch, mask/unmask/ack, and legacy irqdomain creation.
- Key symbols/config: `i8259_irq()`, cached masks `cached_A1/cached_21`, `i8259_pic`, resource reservations for `0x20/0x21`, `0xa0/0xa1`, `0x4d0/0x4d1`, and `i8259_init()`.
- Dependencies/integration/risks: integrates with low-level port I/O and legacy ISA/PCI interrupt ack paths; comments already note poll mode is broken on some systems, and the driver forces level handlers for all mapped lines even though real ISA semantics vary.

## `sources/bpf-next/arch/powerpc/sysdev/indirect_pci.c`
- Purpose: generic indirect PCI config-space access implementation for PowerPC host bridges.
- Key symbols/config: `__indirect_read_config()`, `indirect_write_config()`, `setup_indirect_pci()`, and `hose->indirect_type` flags controlling endian, cfg-type, extended-register, broken-cache-line, and primary-bus quirks.
- Dependencies/integration/risks: central dependency for several board bridges; behavior is highly flag-driven and embeds silicon workarounds in the generic path, with no visible unmap/teardown for the config mappings.

## `sources/bpf-next/arch/powerpc/sysdev/ipic.c`
- Purpose: full IPIC interrupt-controller implementation for Freescale systems, including source metadata, irq chips, DT domain setup, priority programming, MCP/error status access, and suspend/resume state save.
- Key symbols/config: large `ipic_info[]` source map, `ipic_{mask,unmask,ack}_irq`, `ipic_set_irq_type()`, `ipic_init()`, `ipic_get_irq()`, default-priority helpers, and syscore suspend/resume hooks.
- Dependencies/integration/risks: depends on MMIO register map from `asm/ipic.h`, irqdomain, DT resource lookup, and `fsl_deep_sleep()`; visible design centers on a singleton `primary_ipic`, only external IRQs support edge triggering, and the static source table is a critical ABI-like map worth studying before changing routing or numbering.

## `sources/bpf-next/arch/powerpc/sysdev/ipic.h`
- Purpose: private IPIC definitions shared by `ipic.c`.
- Key symbols/config: `NR_IPIC_INTS`, external IRQ numbering constants, priority/control bit macros, `struct ipic`, and per-source metadata `struct ipic_info`.
- Dependencies/integration/risks: header encodes the source-numbering contract consumed by `ipic.c`; any mismatch with hardware docs would affect all mask/ack/priority operations.

## `sources/bpf-next/arch/powerpc/sysdev/mmio_nvram.c`
- Purpose: MMIO-backed NVRAM implementation that plugs into `ppc_md` NVRAM callbacks.
- Key symbols/config: global mapping state (`mmio_nvram_start`, `mmio_nvram_len`), locked byte/block read/write helpers, `mmio_nvram_get_size()`, and `mmio_nvram_init()`.
- Dependencies/integration/risks: DT lookup uses node type/compatible `"nvram"` and `of_address_to_resource()`; there is no teardown path, and access is serialized with a single spinlock around raw MMIO copies.

## `sources/bpf-next/arch/powerpc/sysdev/mpc5xxx_clocks.c`
- Purpose: helper to find bus frequency for MPC5xxx firmware nodes by walking up the firmware-node parent chain.
- Key symbols/config: `mpc5xxx_fwnode_get_bus_frequency()` and exported symbol.
- Dependencies/integration/risks: uses generic firmware-node property API rather than OF-only calls; returns `0` when absent, so callers must treat `0` as “unknown” rather than a valid clock.

## `sources/bpf-next/arch/powerpc/sysdev/mpic.c`
- Purpose: core OpenPIC/MPIC driver for multiple PowerPC platforms, covering MMIO/DCR access, source/IPI/timer programming, irqdomain integration, SMP IPIs, affinity, platform quirks, suspend/resume, and optional HT/MSI/Freescale error-interrupt support.
- Key symbols/config: register-access layer (`_mpic_read/_write` and wrappers), `mpic_alloc()/mpic_init()`, host-domain map/xlate, irq chips for normal/IPI/timer/HT cases, source vector/destination helpers, HT fixup scans, FSL version/error-int handling, and CPU bringup/teardown paths.
- Dependencies/integration/risks: this is a high-complexity hub depending on OF, PCI/MSI, SMP, PM, KVM/HT quirks, and helper hooks from `mpic.h`; visible risks include global singleton state (`mpic_primary`), compile-time feature maze, busy-wait loops on mask/unmask, and a noted allocation/mapping leak path when irq-domain creation fails.

## `sources/bpf-next/arch/powerpc/sysdev/mpic.h`
- Purpose: private MPIC support header declaring optional MSI and Freescale error-interrupt helpers plus common control APIs.
- Key symbols/config: conditional stubs for `mpic_msi_*`, `mpic_pasemi_msi_init()`, `mpic_map_error_int()/mpic_err_int_init()/mpic_setup_error_int()`, and exported core helpers like `mpic_set_irq_type()` and `mpic_reset_core()`.
- Dependencies/integration/risks: this header isolates optional subsystems behind config guards; callers must handle stub return values like `-1` or no-op semantics.

## `sources/bpf-next/arch/powerpc/sysdev/mpic_msgr.c`
- Purpose: platform driver for Freescale MPIC message-register blocks, exposing allocation and enable/disable of message registers.
- Key symbols/config: global register registry `mpic_msgrs`, alias-based block ordering (`mpic_msgr_number_of_blocks()`, `mpic_msgr_block_number()`), per-register state in `struct mpic_msgr`, and probe logic keyed by `"fsl,mpic-v3.1-msgr"`.
- Dependencies/integration/risks: depends on DT aliases such as `mpic-msgr-blockN`, OF MMIO/IRQ parsing, and exported get/put/enable/disable helpers; alias discovery is fragile and linear, there is no remove path, and raw property access for `mpic-msgr-receive-mask` assumes the visible encoding matches CPU endianness expectations.

## `sources/bpf-next/arch/powerpc/sysdev/mpic_msi.c`
- Purpose: MPIC MSI allocator setup and reservation helpers.
- Key symbols/config: `mpic_msi_reserve_hwirq()`, `mpic_msi_init_allocator()`, and U3-specific fallback `mpic_msi_reserve_u3_hwirqs()` that reserves hardware lines by scanning DT interrupts.
- Dependencies/integration/risks: built on `msi_bitmap`; if DT does not provide `msi-available-ranges`, allocator success depends on the platform-specific fallback path being applicable.

## `sources/bpf-next/arch/powerpc/sysdev/mpic_timer.c`
- Purpose: MPIC global-timer allocator and runtime API for requesting, starting, stopping, querying, and freeing hardware timers, including cascaded timer pairs for long delays.
- Key symbols/config: `struct timer_group_priv`, `struct cascade_priv`, timer request/free APIs, `convert_time_to_ticks()`, `get_cascade_timer()`, DT probe via `"fsl,mpic-global-timer"`, and syscore resume reprogramming.
- Dependencies/integration/risks: depends on OF MMIO/IRQ parsing, `fsl_soc.h` clock helpers, request_irq, and list-managed global timer groups; only global timers support long cascaded intervals, frequency discovery is narrow, and there is no device removal/teardown logic in the visible code.

## `sources/bpf-next/arch/powerpc/sysdev/mpic_u3msi.c`
- Purpose: legacy U3/U4 MSI setup that programs bridge-specific “magic” addresses and maps MSI vectors onto MPIC hardware IRQs.
- Key symbols/config: `find_ht_magic_addr()`, `find_u4_magic_addr()`, setup/teardown hooks installed into each `pci_controller`, custom `mpic_u3msi_chip`, and global `msi_mpic`.
- Dependencies/integration/risks: depends on `msi_bitmap`, PCI capability walking, host-bridge compatibility checks, and MPIC IRQ mapping; code explicitly says MSI-X is untested, uses a global singleton MPIC, and relies on hardware-specific address encoding tricks.

## `sources/bpf-next/arch/powerpc/sysdev/msi_bitmap.c`
- Purpose: generic hardware-IRQ bitmap allocator used by MPIC MSI code and similar consumers.
- Key symbols/config: aligned allocator/free/reserve helpers, DT range handling via `msi_bitmap_reserve_dt_hwirqs()`, slab-vs-memblock allocation in `msi_bitmap_alloc()`, and optional built-in selftests.
- Dependencies/integration/risks: depends on kernel bitmap helpers, OF, and early-boot memblock; an important study point is that DT range reservation first marks the whole bitmap reserved and then releases allowed ranges.

## `sources/bpf-next/arch/powerpc/sysdev/of_rtc.c`
- Purpose: instantiate platform RTC devices from OF-compatible memory-mapped RTC nodes.
- Key symbols/config: static compatibility table currently mapping `"ds1743-nvram"` to `"rtc-ds1742"`, `of_instantiate_rtc()`, and `platform_device_register_simple()`.
- Dependencies/integration/risks: small one-shot platform-device factory; it allocates `struct resource` dynamically and does not show any cleanup on error/success because ownership passes into platform-device registration.

## `sources/bpf-next/arch/powerpc/sysdev/rtc_cmos_setup.c`
- Purpose: register a `rtc_cmos` platform device from OF-described PC-style RTC hardware.
- Key symbols/config: `add_rtc()` `fs_initcall`, compatible-node probes for `"pnpPNP,b00"`, `"chrp,iic"`, and `"pnpPNP,000"`, plus the hard check that DT IO base matches `RTC_PORT(0)`.
- Dependencies/integration/risks: tightly tied to i8259-style IRQ numbering (`8`) and hardcoded CMOS IO layout; if DT deviates from those assumptions, init aborts.

## `sources/bpf-next/arch/powerpc/sysdev/tsi108_dev.c`
- Purpose: TSI108 bridge helpers plus OF-based registration of TSI108 ethernet platform devices.
- Key symbols/config: CSR-base helpers (`get_csrbase()`, `get_vir_csrbase()`), `tsi108_eth_of_init()` arch initcall, and population of `hw_info` with MAC/MDIO/PHY/IRQ details from DT.
- Dependencies/integration/risks: depends on OF address/IRQ/MAC helpers and TSI108-specific `hw_info`; visible code assumes several DT properties exist (`mdio-handle`, `phy-handle`, `reg`) and shows a notable integration detail: it prepares an IRQ resource in `r[1]` but registers the platform device with only one resource.

## `sources/bpf-next/arch/powerpc/sysdev/tsi108_pci.c`
- Purpose: TSI108 PCI host-bridge support, including direct config-space access, bridge error clearing, host-bridge setup, and cascaded PCI INTA-D interrupt routing.
- Key symbols/config: config address macro `tsi_mk_config_addr`, direct `pci_ops`, `tsi108_clear_pci_error()`, PCI interrupt router registers, legacy irqdomain for four PCI lines, and `tsi108_irq_cascade()`.
- Dependencies/integration/risks: depends on TSI108 CSR accessors, OF bridge ranges, exception-table guarded loads for config reads, and a parent interrupt source; child interrupt dispatch uses a rotating static mask and temporarily disables the PCI block interrupt until re-enabled by child unmask.

## `sources/bpf-next/arch/powerpc/sysdev/udbg_memcons.c`
- Purpose: in-memory early-debug console backend with circular output buffer and polled input buffer.
- Key symbols/config: global `struct memcons memcons`, static buffers sized by `CONFIG_PPC_MEMCONS_OUTPUT_SIZE` and `CONFIG_PPC_MEMCONS_INPUT_SIZE`, `memcons_putc()`, `memcons_getc_poll()`, `memcons_getc()`, and `udbg_init_memcons()`.
- Dependencies/integration/risks: integrates by assigning `udbg_putc/getc/getc_poll`; there is no locking, only barriers, so this is aimed at simple debug use rather than fully concurrent console semantics.

## `sources/bpf-next/arch/powerpc/sysdev/xics/Kconfig`
- Purpose: Kconfig definitions for XICS interrupt-controller support and its ICP/ICS backend variants.
- Key symbols/config: `PPC_XICS` selects `PPC_SMP_MUXED_IPI` and `HARDIRQS_SW_RESEND`; backend bools `PPC_ICP_NATIVE`, `PPC_ICP_HV`, `PPC_ICS_RTAS`, `PPC_ICS_NATIVE`.
- Dependencies/integration/risks: all options default `n`; backend selection is compile-time and mirrors the split visible in `xics-common.c`.

## `sources/bpf-next/arch/powerpc/sysdev/xics/Makefile`
- Purpose: build wiring for XICS components.
- Key symbols/config: always builds `xics-common.o`; backend objects are selected by the corresponding config symbols, with OPAL backends under `CONFIG_PPC_POWERNV`.
- Dependencies/integration/risks: object list reflects the runtime selection order implemented in common code.

## `sources/bpf-next/arch/powerpc/sysdev/xics/icp-hv.c`
- Purpose: hypervisor-call-based ICP backend for XICS on pSeries/LPAR environments.
- Key symbols/config: wrappers around `H_XIRR`, `H_CPPR`, `H_EOI`, `H_IPI`; `icp_hv_get_irq()`, `icp_hv_eoi()`, priority/IPI helpers, and `icp_hv_ops`.
- Dependencies/integration/risks: depends on PAPR hypercalls, `xics_host`, and shared XICS CPPR stack helpers; failures are mostly logged/WARNed, and unknown vectors are delegated to common XICS masking logic.

## `sources/bpf-next/arch/powerpc/sysdev/xics/icp-native.c`
- Purpose: native MMIO ICP backend for XICS, with KVM latch integration and per-CPU interrupt-presentation mappings.
- Key symbols/config: `struct icp_ipl`, `icp_native_regs[NR_CPUS]`, MMIO xirr/qirr helpers, `icp_native_get_irq()`, IPI handling, offline-CPU flush helpers, and DT-driven `ibm,interrupt-server-ranges` mapping.
- Dependencies/integration/risks: depends on OF MMIO resources, KVM PPC helpers, and CPU-present/hard-ID mapping; comments explicitly note the hard-CPU-ID == interrupt-server-ID assumption is theoretically broken.

## `sources/bpf-next/arch/powerpc/sysdev/xics/icp-opal.c`
- Purpose: OPAL-based ICP fallback implementation.
- Key symbols/config: `opal_int_get_xirr()`, `opal_int_eoi()`, `opal_int_set_cppr()`, `opal_int_set_mfrr()` wrappers, IPI helpers, and `icp_opal_ops`.
- Dependencies/integration/risks: depends on OPAL firmware and KVM host-IPI helpers; visible comments note a semantic mismatch where OPAL XIVE cannot implement “IPI only, no externals” CPPR behavior exactly.

## `sources/bpf-next/arch/powerpc/sysdev/xics/ics-native.c`
- Purpose: native MMIO ICS backend that programs XIVE entries for source interrupt routing and masking.
- Key symbols/config: `struct ics_native`, `ics_native_xive()`, unmask/mask/startup/affinity hooks, `interrupt-ranges` parsing, and `xics_register_ics()` via `ics_native_add_one()`.
- Dependencies/integration/risks: depends on OF MMIO mapping and common XICS server-selection logic; if multiple interrupt ranges are present, the code warns and only supports one.

## `sources/bpf-next/arch/powerpc/sysdev/xics/ics-opal.c`
- Purpose: OPAL-managed ICS backend.
- Key symbols/config: `opal_get_xive()/opal_set_xive()` wrappers, server mangling/unmangling helpers, `ics_opal_irq_chip`, and singleton `ics_hal`.
- Dependencies/integration/risks: depends on OPAL firmware, common XICS affinity selection, and the currently trivial “link bits” server encoding; `host_match()` always returns true, so this backend is intentionally global.

## `sources/bpf-next/arch/powerpc/sysdev/xics/ics-rtas.c`
- Purpose: RTAS-managed ICS backend for XICS.
- Key symbols/config: RTAS tokens `ibm_get_xive`, `ibm_set_xive`, `ibm_int_on`, `ibm_int_off`; irq chip hooks for startup/mask/unmask/affinity; and singleton `ics_rtas`.
- Dependencies/integration/risks: depends on RTAS services being present and on common XICS server routing; host matching deliberately excludes only legacy `"chrp,iic"` parents, so this backend claims most non-8259 OF interrupts.

## `sources/bpf-next/arch/powerpc/sysdev/xics/xics-common.c`
- Purpose: shared XICS orchestration layer that picks ICP/ICS backends, owns the XICS irqdomain, manages CPPR/server state, sets up IPIs, and handles CPU setup/teardown/migration.
- Key symbols/config: globals `icp_ops`, `xics_host`, `xics_default_server`, `xics_ics`; `xics_init()`, `xics_register_ics()`, host-domain map/xlate, `xics_get_irq_server()`, `xics_setup_cpu()`, and hotplug helpers.
- Dependencies/integration/risks: this is the central glue between backend-specific ICP/ICS code and generic IRQ core; visible limitations include single-ICS registration, a reduced affinity model (“all CPUs” or effectively one CPU), and hotplug migration logic that scans every IRQ descriptor.

## `sources/bpf-next/arch/powerpc/sysdev/xive/Kconfig`
- Purpose: Kconfig definitions for PowerPC XIVE interrupt support.
- Key symbols/config: base `PPC_XIVE` selects `PPC_SMP_MUXED_IPI` and `HARDIRQS_SW_RESEND`; `PPC_XIVE_NATIVE` depends on `PPC_POWERNV`; `PPC_XIVE_SPAPR` selects `PPC_XIVE`.
- Dependencies/integration/risks: pure config surface; separates native PowerNV and sPAPR implementations.

## `sources/bpf-next/arch/powerpc/sysdev/xive/Makefile`
- Purpose: build wiring for XIVE support.
- Key symbols/config: always builds `common.o`; conditionally builds `native.o` and `spapr.o`.
- Dependencies/integration/risks: the directory’s runtime behavior is split by the same config choices exposed in `Kconfig`.
