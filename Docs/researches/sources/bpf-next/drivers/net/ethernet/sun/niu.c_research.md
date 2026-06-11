# Research: sources/bpf-next/drivers/net/ethernet/sun/niu.c

Source group: `group-002660-b6a605791bd0`
Grouped report: `Docs/researches/groups/group-002660-b6a605791bd0_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/niu.c`

Neptune/Sun NIU Ethernet driver for Linux, covering device discovery, per-port bring-up, DMA rings, interrupt/NAPI flow, MAC/PCS/XPCS/IPP/ZCP/FFLP/classifier programming, PHY/SERDES management, statistics, ethtool, suspend/resume, and both PCI and SPARC OF platform attachment. The file is the driver’s main integration unit: it binds the hardware-specific register protocol to `net_device`/NAPI/ethtool lifecycles.

**Important symbols and configuration**
- `union niu_page` / `niu_next_page()`: aliases `struct page.mapping` as a linked-list pointer for RX page tracking; explicitly works around randstruct warnings. This is unusual and fragile because it depends on page layout assumptions.
- Register access helpers: `nr64/nw64`, `nr64_mac`, `nr64_ipp`, `nr64_pcs`, `nr64_xpcs`; most of the file is hardware sequencing through these.
- Poll/wait helpers: `__niu_wait_bits_clear*`, `niu_set_and_wait_clear*`, `mdio_wait()`. Core pattern is “write control bit, poll until hardware clears it”.
- PHY/SERDES ops tables: `struct niu_phy_ops` instances such as `phy_ops_10g_fiber`, `phy_ops_1g_copper`, `phy_ops_10g_fiber_hotplug`; `niu_determine_phy_disposition()` selects behavior from flags/platform.
- Parent/shared state: `struct niu_parent` is used for port grouping, shared interrupt-group mapping, classifier state, RDC tables, and discovered PHY topology. `niu_get_parent()`/`niu_put_parent()` manage this cross-port object.
- Link bring-up path: `niu_init_link()` -> `niu_serdes_init()` -> `niu_xcvr_init()` -> `niu_link_status()`. Link status is later polled by `niu_timer()`.
- RX/TX rings: `niu_alloc_channels()`, `niu_init_one_rx_channel()`, `niu_init_one_tx_channel()`, `niu_process_rx_pkt()`, `niu_start_xmit()`, `release_tx_packet()`.
- Classifier/TCAM/FFLP: `fflp_early_init()`, `niu_init_classifier_hw()`, TCAM/hash/VLAN helpers, ethtool RX flow classification handlers.
- Device entry points: `niu_open`, `niu_close`, `niu_start_xmit`, `niu_change_mtu`, `niu_tx_timeout`, `niu_get_stats`, `niu_set_rx_mode`, ethtool ops table, PCI probe/remove, OF probe/remove, module init/exit.

**Dependencies and integration role**
- Kernel subsystems used directly: PCI, DMA-mapping, `net_device`, NAPI, ethtool, MDIO/MII register conventions, timers, workqueues, OF/platform device support, and standard SKB/page APIs.
- Hardware descriptions are split: this file contains sequencing logic, while register offsets/bitfields, struct layouts, and constants are pulled from `niu.h`.
- Dual attachment model:
  - PCI path uses coherent/DMA APIs via `niu_pci_ops`.
  - SPARC OF path uses direct physical mappings via `niu_phys_ops`.
- The file also acts as the policy layer for platform detection: VPD/SPROM/OF properties are parsed to determine port count, PHY type, MAC/XMAC vs BMAC, hotplug behavior, and RX/TX channel partitioning.

**Key implementation flows**
- Initialization/probe:
  - `niu_pci_init_one()` / `niu_of_probe()` allocate `net_device`, map registers, get/create shared parent, fetch invariants, register netdev.
  - `niu_get_invariants()` performs port/type discovery, interrupt-group setup, classifier SW state init, link config init, PHY disposition, and initial link init.
- Open/close:
  - `niu_open()` allocates channels, requests IRQs, enables NAPI, initializes hardware, arms timer/interrupts, and starts TX queues.
  - `niu_close()` performs full shutdown, frees IRQs/channels, and turns LED off.
- RX path:
  - Hardware posts completions to RCR; driver resolves DMA address back to pages via the page-hash table (`niu_find_rxpage()`), builds SKBs using page frags, and replenishes RBR pages lazily.
  - NAPI poll is grouped by LDG interrupt groups via `niu_poll_core()`.
- TX path:
  - `niu_start_xmit()` prepends NIU TX header, maps linear/frags, emits descriptors, rings `TX_RING_KICK()`.
  - Completion/accounting is interrupt-driven through `niu_tx_work()` and `release_tx_packet()`.
- Reset/error handling:
  - Slowpath interrupt handling dispatches RX/TX/MIF/MAC/core errors.
  - `niu_reset_task()` tears down hardware, rebuilds rings/hardware, then resumes traffic after timeouts or fatal conditions.

**Risks and sharp edges**
- `union niu_page` abuses `struct page` internals; correctness depends on layout and page lifetime discipline.
- Many hardware waits are busy loops with fixed limits (`udelay`/`mdelay`), so failures can be timing-sensitive and hard to reproduce.
- Shared-parent state is heavily mutable across ports; correct use of `parent->lock` vs `np->lock` is essential to avoid races in classifier/interrupt/PHY setup.
- RX page recycling is subtle: page unlink/unmap/free conditions depend on exact DMA address arithmetic and RBR block sizing.
- `niu_change_mtu()` rewrites `dev->mtu` before the full reinit outcome is known; if later steps fail, caller-visible state may not match hardware readiness until a subsequent recovery.
- Some code paths are explicitly partial or legacy:
  - IPv6 ethtool RX flow programming/readback is mostly unimplemented.
  - Several diagnostic/read helpers are compiled out with `#if 0`.
  - Hotplug PHY detection contains special fallback assumptions for absent MDIO/back-to-back XAUI cases.
- The file is full of hardware-specific magic values and board-model string branching; behavior is highly platform-dependent.

**Study notes**
- Best entry points for understanding structure: `niu_get_invariants()`, `niu_init_hw()`, `niu_open()`, `niu_start_xmit()`, `niu_process_rx_pkt()`, `niu_interrupt()`.
- For link logic, follow `niu_determine_phy_disposition()` and the `phy_ops_*` tables first; they explain most platform/PHY branching.
- For classification, read `fflp_early_init()` -> `niu_init_classifier_hw()` -> ethtool RXNFC helpers as one unit.
- For interrupt design, distinguish:
  - fastpath packet service via LDG/NAPI (`niu_schedule_napi`, `niu_poll_core`)
  - slowpath error/MAC/MIF/device handling (`niu_slowpath_interrupt`)
- The file is effectively both HAL and driver policy layer; most nontrivial behavior comes from sequencing hardware blocks in the correct order rather than from complex algorithms.
