## `sources/bpf-next/drivers/net/ethernet/8390/ne.c`
- Purpose: ISA/ISAPnP NE1000/NE2000-family NS8390 driver using programmed I/O, not shared memory. It handles probing, reset, remote-DMA packet moves, module/device lifecycle, and power management.
- Important symbols/config: `MAX_NE_CARDS`, module params `io[]`, `irq[]`, `bad[]`, `ne_msg_enable`; probe helpers `do_ne_probe()`, `ne_probe_isapnp()`, `ne_probe1()`; data-move/reset hooks `ne_reset_8390()`, `ne_get_8390_hdr()`, `ne_block_input()`, `ne_block_output()`. Compile-time toggles include `SUPPORT_NE_BAD_CLONES`, `NE_SANITY_CHECK`, `NE_RW_BUGFIX`, `PACKETBUF_MEMSIZE`.
- Dependencies: Linux netdev/platform/ISA PnP APIs, low-level port I/O, and the shared 8390 core via `8390.h` (`alloc_eip_netdev()`, `NS8390p_init()`, `eip_interrupt`, `eip_netdev_ops`, global `ei_status`).
- Integration role: binds as platform driver `ne_driver`; module init may create synthetic platform devices for configured ISA slots, then probes ports or PnP IDs and registers a `net_device`.
- Risks: heavy reliance on the global `ei_status` means per-device isolation is weak; `ei_status.priv` stores PnP state globally, so multi-device behavior is subtle. Probe/reset logic uses timing-sensitive busy waits and card-signature heuristics, including “bad clone” fallback paths.
- Study notes: the driver distinguishes 8-bit vs 16-bit cards by duplicated SAPROM reads, adjusts buffer page layout accordingly, and uses remote DMA completion (`ENISR_RDC`) plus reset acknowledgment as core liveness checks.

## `sources/bpf-next/drivers/net/ethernet/8390/ne2k-pci.c`
- Purpose: PCI NE2000-clone driver layered on the 8390 core, with chipset-specific I/O width quirks and optional full-duplex programming.
- Important symbols/config: module params `ne2k_msg_enable`, `options[]`, `full_duplex[]`; PCI ID table `ne2k_pci_tbl`; clone metadata `pci_clone_list[]`; flags stored in `ei_status.ne2k_flags` such as `ONLY_16BIT_IO`, `ONLY_32BIT_IO`, `FORCE_FDX`, `REALTEK_FDX`, `HOLTEK_FDX`, `STOP_PG_0x60`.
- Dependencies: PCI subsystem, ethtool, port I/O, and 8390 core APIs (`alloc_ei_netdev()`, `NS8390_init()`, `ei_interrupt`, `ei_open/close`, `ei_*` netdev ops). Uses 16-bit or 32-bit remote-DMA data paths depending on clone flags.
- Integration role: `module_pci_driver(ne2k_driver)` registers the driver; `ne2k_pci_init_one()` enables the device, validates BAR0 as I/O space, reads SAPROM, configures `ei_status`, and registers the netdev.
- Risks: also relies on global `ei_status`, so chipset flags and private pointer storage are not obviously per-device-safe. Timing loops for reset/RDC are short and hardware-specific. Full-duplex setup is clone-specific “magic sequence” programming with limited validation.
- Study notes: unlike ISA `ne.c`, this assumes at least 16-bit access, opportunistically uses 32-bit `inl/outsl/insl`, and exposes message-level tuning through ethtool.

## `sources/bpf-next/drivers/net/ethernet/8390/pcnet_cs.c`
- Purpose: PCMCIA/CardBus-era NE2000-compatible driver for many card variants, supporting both remote-DMA mode and shared-memory mode, plus MII management for certain D-Link chipsets.
- Important symbols/config: module params `if_port`, `use_big_buf`, `mem_speed`, `delay_output`, `delay_time`, `use_shmem`, `full_duplex`, `hw_addr[]`; hardware tables `hw_info[]`, `pcnet_ids[]`; private state `struct pcnet_dev`; setup helpers `pcnet_try_config()`, `setup_dma_config()`, `setup_shmem_window()`.
- Dependencies: PCMCIA core (`pcmcia_*` APIs, CIS matching, firmware CIS files), 8390 core, low-level I/O and timer APIs, MII bit-banging helpers (`mdio_read/write()`), plus Linux netdev registration.
- Integration role: `module_pcmcia_driver(pcnet_driver)` probes cards, allocates an `ei` netdev with appended `pcnet_dev`, discovers MAC/quirks via memory window or PROM reads, chooses DMA vs shared-memory data path, and registers the interface.
- Risks: very large compatibility matrix and multiple probing fallbacks make behavior hardware-dependent. Shared-memory setup scribbles/test-writes memory windows. Watchdog-based interrupt recovery and PHY switching logic indicate known interrupt/link instability on some cards.
- Study notes: this file is a good map of old PCMCIA Ethernet patterns: CIS-driven matching, dynamic I/O window negotiation, vendor-specific MAC extraction, and per-card flags controlling transceiver, duplex, and memory mode.

## `sources/bpf-next/drivers/net/ethernet/8390/stnic.c`
- Purpose: SH7750 SolutionEngine-specific NS DP83902A driver for the ST-NIC board, using custom memory-mapped halfword accessors instead of generic port I/O.
- Important symbols/config: hardcoded MAC fallback `stnic_eadr[]`, register aliases and MMIO helpers `STNIC_READ/WRITE()`, board hooks `stnic_reset()`, `stnic_get_hdr()`, `stnic_block_input()`, `stnic_block_output()`, `stnic_init()`.
- Dependencies: SH/SolutionEngine platform headers (`mach-se`, `machvec`, optional BIOS MAC fetch), 8390 core (`alloc_ei_netdev()`, `NS8390_init()`, `ei_interrupt`, `ei_netdev_ops`), direct physical-address MMIO macros like `PA_83902`.
- Integration role: module init probes only on `MACH_SE`, allocates one global `stnic_dev`, requests a fixed IRQ, wires 8390 callbacks, initializes the controller, and registers the netdev.
- Risks: single-device global design, hardcoded/fallback MAC, fixed IRQ/base assumptions, and architecture-specific raw MMIO accesses. Cleanup assumes probe succeeded and `stnic_dev` is valid.
- Study notes: this file shows the minimum 8390 integration surface on a non-PC bus: reset, header read, block input/output, and initial `ei_status` page layout.

## `sources/bpf-next/drivers/net/ethernet/8390/xsurf100.c`
- Purpose: glue driver for the Amiga Zorro X-Surf 100 card, adapting its FPGA register/data windows to the generic `ax88796` platform driver.
- Important symbols/config: X-Surf address constants (`XS100_IRQSTATUS_BASE`, `XS100_8390_BASE`, `XS100_8390_DATA32_*`), platform data wrapper `struct xsurf100_ax_plat_data`, 32-bit data movers `z_memcpy_fromio32()`, `z_memcpy_toio32()`, and custom block I/O hooks `xs100_block_input/output()`.
- Dependencies: Zorro bus, platform device APIs, Amiga IRQ constants, Zorro MMIO helpers, and `net/ax88796.h`. It also pulls in `8390.h` to reuse NE-style register naming.
- Integration role: `xsurf100_probe()` reserves control/data windows, maps them, fills `ax_plat_data`, overrides block I/O for fast 32-bit transfers, then registers a child platform device named `"ax88796"` with resources and platform data.
- Risks: probe passes stack-assembled platform data to `platform_device_register_resndata()`, so correctness depends on that API copying the payload. Tail byte/word handling mixes 32-bit bulk paths with 16/8-bit port accesses. IRQ qualification is FPGA-specific.
- Study notes: this is mostly an adapter layer; the real MAC logic is delegated to the AX88796 driver, while this file optimizes the transport path and resource plumbing.

## `sources/bpf-next/drivers/net/ethernet/8390/zorro8390.c`
- Purpose: Amiga Zorro-II NS8390/RTL8019AS driver for Ariadne II and X-Surf boards, embedding the older `lib8390.c` core directly.
- Important symbols/config: `cards[]` maps Zorro IDs to board names and register offsets; local NE register offsets are doubled for 16-bit spaced MMIO; core callbacks `zorro8390_reset_8390()`, `zorro8390_get_8390_hdr()`, `zorro8390_block_input()`, `zorro8390_block_output()`.
- Dependencies: Zorro bus, Amiga IRQ/memory helpers, and in-file inclusion of `lib8390.c`, which exports `__NS8390_init`, `__ei_interrupt`, `__ei_open`, etc. Uses `z_readb/z_writeb/z_readw/z_writew`.
- Integration role: `zorro8390_init_one()` matches supported boards, allocates an `ei` netdev, reserves MMIO, initializes the board via `zorro8390_init()`, and registers the netdev; removal frees IRQ, region, and netdev.
- Risks: shared legacy style with direct inclusion of `lib8390.c`, global `ei_status`, and hardware-timed RDC/reset loops. Per-board behavior is encoded by fixed offsets rather than discoverable resources.
- Study notes: unlike `xsurf100.c`, this file owns the full 8390 datapath itself rather than delegating to another MAC driver.

## `sources/bpf-next/drivers/net/ethernet/Kconfig`
- Purpose: top-level Ethernet driver Kconfig menu controlling vendor submenus and a few standalone drivers.
- Important symbols/config: `menuconfig ETHERNET`, `config MDIO`, plus direct driver options like `CX_ECAT`, `JME`, `KORINA`, `LANTIQ_ETOP`, `LANTIQ_XRX200`, `FEALNX`, `ETHOC`, `OA_TC6`.
- Dependencies: mostly `NET`; individual entries add architecture, bus, CRC32, MII, PHYLIB, or COMPILE_TEST constraints.
- Integration role: sources vendor-specific sub-Kconfigs, including `drivers/net/ethernet/8390/Kconfig`, `actions/Kconfig`, and `adaptec/Kconfig`, so it is the configuration root for this subtree.
- Risks: none algorithmic; the main study point is understanding that build reachability is determined here before the Makefiles matter.
- Study notes: `MDIO` is defined at this level, which matters for drivers such as `owl-emac` that depend on PHY/MDIO support indirectly.

## `sources/bpf-next/drivers/net/ethernet/Makefile`
- Purpose: top-level build routing for Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_NET_VENDOR_8390) += 8390/`, `obj-$(CONFIG_NET_VENDOR_ACTIONS) += actions/`, plus many other vendor directories; standalone objects like `ec_bhf.o`, `jme.o`, `korina.o`, `ethoc.o`, `oa_tc6.o`.
- Dependencies: Kconfig symbols decide whether directories or objects enter the build.
- Integration role: this is the build-system entry point that makes the 8390 and Actions subtrees compile when their config symbols are enabled.
- Risks: no runtime logic; only build reachability and symbol naming consistency matter.
- Study notes: for this work item, the critical lines are the ones pulling in `8390/` and `actions/`.

## `sources/bpf-next/drivers/net/ethernet/actions/Kconfig`
- Purpose: vendor submenu for Actions Semi Ethernet drivers.
- Important symbols/config: `NET_VENDOR_ACTIONS` gate and `OWL_EMAC` tristate.
- Dependencies: vendor menu depends on `ARCH_ACTIONS || COMPILE_TEST`; `OWL_EMAC` selects `PHYLIB`.
- Integration role: exposes the single in-tree Actions Ethernet MAC in this subset, `owl-emac`.
- Risks: minimal; no explicit `MDIO` select here, so PHY/MDIO behavior depends on broader networking selections and the driver’s direct use of PHY APIs.
- Study notes: enabling the vendor menu alone does not build anything; `OWL_EMAC` must also be selected.

## `sources/bpf-next/drivers/net/ethernet/actions/Makefile`
- Purpose: build rules for Actions Semi Ethernet sources.
- Important symbols/config: `obj-$(CONFIG_OWL_EMAC) += owl-emac.o`.
- Dependencies: controlled solely by `CONFIG_OWL_EMAC`.
- Integration role: binds the Kconfig symbol to compilation of the Actions MAC driver object.
- Risks: none beyond normal Kconfig/Makefile symbol drift.
- Study notes: simple one-driver vendor directory.

## `sources/bpf-next/drivers/net/ethernet/actions/owl-emac.c`
- Purpose: full platform Ethernet MAC driver for Actions Semi Owl SoCs with DMA descriptor rings, NAPI, PHY/MDIO integration, suspend/resume, and multicast/setup-frame programming.
- Important symbols/config: ring helpers (`owl_emac_ring_*`), DMA mapping helpers, IRQ control (`owl_emac_irq_*`), MAC reset/control (`owl_emac_core_hw_reset()`, `owl_emac_core_sw_reset()`), TX/RX paths (`owl_emac_ndo_start_xmit()`, `owl_emac_rx_process()`), NAPI poller `owl_emac_poll()`, PHY plumbing `owl_emac_mdio_*()`, `owl_emac_phy_init()`, and workqueue-based recovery `owl_emac_reset_task()`.
- Dependencies: platform/MMIO/DMA APIs, clocks, reset controller, OF PHY/MDIO, NAPI, ethtool, and the register/descriptor contract in `owl-emac.h`.
- Integration role: `module_platform_driver(owl_emac_driver)` binds to DT compatible `"actions,owl-emac"`, allocates a `net_device`, maps registers, allocates coherent RX/TX rings, sets up IRQ/NAPI/PHY, and registers the interface.
- Risks: comments explicitly document MAC hardware bugs: CSR7 interrupt masking side effects, TX queue freezes, and uncleared TX descriptor OWN bits. Recovery relies on queue serialization, NAPI, and scheduled MAC reset work. Multicast filtering is limited to `OWL_EMAC_MAX_MULTICAST_ADDRS`, otherwise it falls back to pass-all-multicast.
- Study notes: this is architecturally very different from the 8390 files: descriptor DMA rather than remote DMA, per-device private state instead of global `ei_status`, managed resources (`devm_*`), and explicit PHY state synchronization.

## `sources/bpf-next/drivers/net/ethernet/actions/owl-emac.h`
- Purpose: register map, bitfields, descriptor layouts, constants, and private-structure definitions for `owl-emac.c`.
- Important symbols/config: CSR register offsets and masks (`OWL_EMAC_REG_MAC_CSR*`, `OWL_EMAC_BIT_*`, `OWL_EMAC_MSK_*`), descriptor bits for RX/TX ownership/error/state, limits (`OWL_EMAC_RX_RING_SIZE`, `OWL_EMAC_TX_RING_SIZE`, MTU/frame sizes), and structures `owl_emac_ring_desc`, `owl_emac_ring`, `owl_emac_addr_list`, `owl_emac_priv`.
- Dependencies: standard networking types (`ETH_*`, `HZ`, `dma_addr_t`, `phy_interface_t`, `struct napi_struct`, `struct clk_bulk_data`, `struct reset_control`).
- Integration role: acts as the driver ABI between `owl-emac.c` logic and hardware register/descriptor encoding.
- Risks: duplicated macro definition `OWL_EMAC_VAL_MAC_CSR10_OPCODE_WR` appears twice; harmless if identical, but easy to miss during maintenance. Ring indexing assumes power-of-two sizes because `owl_emac_ring_get_next()` uses bitmask wrap.
- Study notes: reading this header first makes the driver easier to follow, especially CSR5/CSR6/CSR7 interrupt and DMA-state handling plus RX/TX descriptor semantics.

## `sources/bpf-next/drivers/net/ethernet/adaptec/Kconfig`
- Purpose: vendor submenu for Adaptec Ethernet drivers.
- Important symbols/config: `NET_VENDOR_ADAPTEC` and `ADAPTEC_STARFIRE`.
- Dependencies: vendor gate depends on `PCI`; `ADAPTEC_STARFIRE` also depends on `PCI` and selects `CRC32` and `MII`.
- Integration role: exposes the `starfire` driver under the Ethernet menu.
- Risks: none in-code; configuration-only.
- Study notes: this file is unrelated to the 8390/Actions runtime code, but it shows the same vendor-menu pattern used throughout the Ethernet subtree.

## `sources/bpf-next/drivers/net/ethernet/adaptec/Makefile`
- Purpose: build rule for Adaptec Ethernet drivers in this subtree slice.
- Important symbols/config: `obj-$(CONFIG_ADAPTEC_STARFIRE) += starfire.o`.
- Dependencies: `CONFIG_ADAPTEC_STARFIRE`.
- Integration role: translates the Kconfig choice into compilation of the `starfire` object.
- Risks: none beyond symbol/build consistency.
- Study notes: like `actions/Makefile`, this is a one-line vendor-directory build hook.
