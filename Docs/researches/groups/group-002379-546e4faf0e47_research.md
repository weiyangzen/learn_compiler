## `sources/bpf-next/drivers/net/ethernet/3com/typhoon.c`
Purpose: full PCI/netdev driver for 3Com 3CR990-family “Typhoon” NICs with firmware-managed rings, runtime/sleep images, NAPI Rx/Tx, ethtool, suspend/resume, and WoL.

Important symbols/configuration:
- Tunables: `rx_copybreak`, `use_mmio`, `multicast_filter_limit`.
- Ring sizing/constants: `TXLO_ENTRIES`, `RX_ENTRIES`, `COMMAND_ENTRIES`, `RXFREE_ENTRIES`, `TX_TIMEOUT`, `PKT_BUF_SZ`, `FIRMWARE_NAME`.
- Core state: `struct typhoon`, `struct typhoon_shared`, `struct rxbuff_ent`, `enum state_values`, `enum completion_wait_values`.
- PCI integration: `typhoon_pci_tbl`, `typhoon_card_info[]`, `typhoon_driver`.
- Firmware/runtime path: `typhoon_request_firmware()`, `typhoon_download_firmware()`, `typhoon_boot_3XP()`, `typhoon_start_runtime()`, `typhoon_stop_runtime()`.

Dependencies:
- Linux PCI, DMA, firmware loader, netdevice/NAPI/ethtool APIs.
- Descriptor/register/command definitions from `typhoon.h`.
- External firmware blob `3com/typhoon.bin`.

Integration role:
- Owns device discovery, coherent DMA ring allocation, firmware validation/download, runtime boot, descriptor management, interrupt/NAPI flow, and ethtool/WoL controls.
- Uses a command/response ring protocol to talk to the onboard 3XP processor rather than programming MAC datapath directly.

Risks:
- Busy-wait command path (`typhoon_issue_command`) spins for responses and is explicitly called out as ~8ms non-preemptable.
- Many comments warn that Hi Tx ring support is unimplemented; helpers like `typhoon_num_free_tx()` and completion logic assume only `txLo`.
- DMA mapping calls in Tx/Rx paths are not followed by explicit mapping-error checks in visible code.
- Firmware/ring interaction is highly endian/order-sensitive; correctness depends on `wmb()/rmb()/smp_wmb()` placement and byte-sized ring indices.
- Sleep/runtime transitions are fragile; several recovery/reset branches exist for firmware quirks (`TYPHOON_WAKEUP_NEEDS_RESET`).

Study notes:
- Good entry points: `typhoon_init_one()`, `typhoon_init_interface()`, `typhoon_start_runtime()`, `typhoon_poll()`, `typhoon_issue_command()`.
- The driver’s design is split between host-managed rings and firmware-managed behavior; understanding `indexes` ownership is key.
- Stats/link state are firmware queries, not simple MMIO register reads.

## `sources/bpf-next/drivers/net/ethernet/3com/typhoon.h`
Purpose: hardware/firmware ABI header for Typhoon descriptors, shared-memory layout, commands, register offsets, boot protocol, offload bits, and firmware image format.

Important symbols/configuration:
- Ring state ABI: `struct basic_ring`, `struct transmit_ring`, `struct typhoon_indexes`, `struct typhoon_interface`.
- Data-path descriptors: `struct tx_desc`, `struct tcpopt_desc`, `struct ipsec_desc`, `struct rx_desc`, `struct rx_free`.
- Control ABI: `struct cmd_desc`, `struct resp_desc`, `struct stats_resp`, `struct sa_descriptor`.
- Command helpers: `INIT_COMMAND_NO_RESPONSE`, `INIT_COMMAND_WITH_RESPONSE`.
- Firmware tooling ABI: `struct typhoon_file_header`, `struct typhoon_section_header`.
- MMIO/register protocol: `TYPHOON_REG_*`, `TYPHOON_BOOTCMD_*`, `TYPHOON_STATUS_*`, interrupt bits, filter/offload/WoL bits.

Dependencies:
- Linux endian types/macros (`__le*`, `__be32`, `cpu_to_le*`).
- Consumed directly by `typhoon.c`.

Integration role:
- Defines the binary contract shared by host driver, onboard firmware, and firmware image parser/loader.
- Packed structs and constant values here are effectively ABI-stable for device operation.

Risks:
- Heavy use of `__packed`; any accidental layout change would break DMA/shared-memory semantics.
- Several fields are “opaque” cookies returned by firmware; misuse would corrupt Tx/Rx reclamation.
- Register/command meanings are partially doc-driven and partially reverse-engineered/commented as such.

Study notes:
- Read this before `typhoon.c`; nearly every function in the C file manipulates these packed formats.
- The same `cmd_desc` layout underpins both transmit descriptors and command/response rings, which explains shared ring-index math.

## `sources/bpf-next/drivers/net/ethernet/8390/8390.c`
Purpose: thin exported wrapper layer around `lib8390.c` for standard 8390 devices without special I/O delay requirements.

Important symbols/configuration:
- Exports `ei_open`, `ei_close`, `ei_start_xmit`, `ei_get_stats`, `ei_set_multicast_list`, `ei_tx_timeout`, `ei_interrupt`, optionally `ei_poll`.
- Publishes `ei_netdev_ops`.
- `__alloc_ei_netdev()` calls `____alloc_ei_netdev()` and installs `ei_netdev_ops`.

Dependencies:
- Includes `lib8390.c` directly, so this translation unit instantiates the generic core with default `ei_inb/ei_outb` behavior.

Integration role:
- Provides reusable symbols for board drivers linked against the generic 8390 core.
- Keeps common netdev ops standardized for several concrete drivers.

Risks:
- Behavior is entirely inherited from `lib8390.c`; bugs there fan out to all consumers.
- Direct inclusion model means compile-time macro environment defines the hardware access semantics.

Study notes:
- This file is mostly plumbing; meaningful logic lives in `lib8390.c`.

## `sources/bpf-next/drivers/net/ethernet/8390/8390.h`
Purpose: shared public header for the NS8390 core and board drivers.

Important symbols/configuration:
- Packet header ABI: `struct e8390_pkt_hdr`.
- Driver-facing API declarations: `ei_*`, `eip_*`, `NS8390_*`, alloc helpers.
- Per-device private state: `struct ei_device` with board callbacks (`reset_8390`, `get_8390_hdr`, `block_input`, `block_output`), ring/page layout, runtime flags, `reg_offset`, `page_lock`, `msg_enable`.
- Register maps and bit definitions: `E8390_*`, `EN0_*`, `EN1_*`, `ENISR_*`, `ENRSR_*`, `ENTSR_*`.
- Convenience macro `ei_status`.

Dependencies:
- Linux netdevice/skbuff/ioport headers.
- Used by `lib8390.c` and all board-specific 8390-family drivers here.

Integration role:
- Serves as the software ABI between generic core and per-board implementations.
- `struct ei_device` is effectively the extension point every board driver must populate correctly.

Risks:
- `ei_status` macro assumes a `dev` identifier is in scope; convenient but easy to misuse.
- Register access abstraction relies on optional `ei_inb/ei_outb`/`EI_SHIFT` macros being defined before inclusion.
- State flags like `dmaing`, `irqlock`, `txing` are concurrency-sensitive and manipulated by both board and core code.

Study notes:
- The core/board split is callback-driven; this header shows the required hooks and state ownership.

## `sources/bpf-next/drivers/net/ethernet/8390/8390p.c`
Purpose: alternate wrapper instantiation of `lib8390.c` for ISA-like hardware requiring delayed port I/O (`inb_p/outb_p`).

Important symbols/configuration:
- Redefines `ei_inb_p`/`ei_outb_p` before including `lib8390.c`.
- Exports `eip_*` symbols and `eip_netdev_ops`.
- `__alloc_eip_netdev()` installs the delayed-I/O netdev ops.

Dependencies:
- Same generic core as `8390.c`, but with different low-level access timing.

Integration role:
- Lets older/slower ISA boards share core logic while preserving bus timing requirements.

Risks:
- Divergence from `8390.c` is minimal by design; any future wrapper mismatch would create subtle behavioral differences.
- Timing-sensitive boards depend on these delayed accesses being used consistently.

Study notes:
- Compare with `8390.c` to see the include-time customization pattern used throughout this subsystem.

## `sources/bpf-next/drivers/net/ethernet/8390/Kconfig`
Purpose: configuration menu for the 8390 driver family and individual board drivers.

Important symbols/configuration:
- Top-level gate: `NET_VENDOR_8390`, dependent on `NET_VENDOR_NATSEMI`.
- Driver options: `AX88796`, `AX88796_93CX6`, `XSURF100`, `HYDRA`, `ARM_ETHERH`, `MAC8390`, `MCF8390`, `NE2000`, `NE2K_PCI`, `APNE`, `PCMCIA_PCNET`, `STNIC`, `ZORRO8390`.
- Common selects: many drivers select `CRC32`; AX88796 selects `PHYLIB`, `MDIO_BITBANG`, optionally `EEPROM_93CX6`.

Dependencies:
- Architecture/platform guards drive availability: `ZORRO`, `ARM && ARCH_ACORN`, `COLDFIRE`, `PCMCIA`, `ISA`, `PCI`, etc.

Integration role:
- Encodes which wrappers/board drivers can be built and ensures supporting subsystems are pulled in.

Risks:
- Several old-platform dependencies mean build coverage is fragmented; `COMPILE_TEST` is only present for some entries.
- Shared core can be built in multiple combinations (`8390.o` vs `8390p.o`) depending on driver.

Study notes:
- Useful for mapping which board files consume the generic 8390 core and which optional support libraries they need.

## `sources/bpf-next/drivers/net/ethernet/8390/Makefile`
Purpose: build wiring for the 8390 family.

Important symbols/configuration:
- Selects wrapper object per board: e.g. `ne.o 8390p.o` for `CONFIG_NE2000`, `ne2k-pci.o 8390.o` for `CONFIG_NE2K_PCI`, `apne.o 8390.o`, `stnic.o 8390.o`.
- Some drivers are standalone and do not link `8390.o` separately because they include `lib8390.c` themselves (`ax88796.o`, `hydra.o`, `mac8390.o`, `mcf8390.o`, `etherh.o`).

Dependencies:
- Kconfig symbols from the same directory.

Integration role:
- Reveals two integration styles in this subsystem:
  - shared exported wrapper object (`8390.o`/`8390p.o`)
  - private instantiation of `lib8390.c` inside a board driver.

Risks:
- The mixed inclusion/export model increases maintenance burden; core changes must remain compatible with both usage patterns.

Study notes:
- This file is the quickest way to see which boards use delayed I/O core vs direct/private core inclusion.

## `sources/bpf-next/drivers/net/ethernet/8390/apne.c`
Purpose: Amiga 1200 PCMCIA NE*000-compatible driver layered on the generic 8390 core.

Important symbols/configuration:
- Probe/init path: `apne_probe()`, `apne_probe1()`, `init_pcmcia()`.
- Board hooks: `apne_reset_8390`, `apne_get_8390_hdr`, `apne_block_input`, `apne_block_output`, `apne_interrupt`.
- Fixed I/O base `IOBASE 0x300`; optional manual config/mac defines are compile-time hacks for unsupported tuple handling.

Dependencies:
- Amiga PCMCIA/Gayle platform APIs, `8390.h`, generic `ei_netdev_ops`.
- Reads CIS tuples (`CISTPL_FUNCID`, `CISTPL_CFTABLE_ENTRY`, `CISTPL_CONFIG`) to configure the socket.

Integration role:
- Performs card/socket setup, detects NE1000/NE2000-style hardware from station PROM, installs board-specific DMA/interrupt callbacks, then delegates packet logic to `NS8390_init()` and exported `ei_*`.

Risks:
- Several comments note missing cleanup/re-enable paths around PCMCIA IRQ disable on probe failure.
- Manual config path is compile-time and brittle.
- Remote DMA helpers spin synchronously and rely on `ei_status.dmaing` for conflict detection only.
- Module-global `apne_owned` enforces singleton ownership.

Study notes:
- Good example of a classic 8390 “glue driver”: all interesting device logic is in I/O shims and socket setup, not packet scheduling.

## `sources/bpf-next/drivers/net/ethernet/8390/ax88796.c`
Purpose: platform-driver wrapper for ASIX AX88796/NE2000-compatible hardware with PHY/MII and optional EEPROM support.

Important symbols/configuration:
- Renames `lib8390.c` internal symbols with `#define __ei_* ax_ei_*` to embed a private 8390 core.
- State: `struct ax_device` extends `struct ei_device` with MDIO bitbang bus, PHY/link state, platform data, optional second mapping.
- Probe/open path: `ax_probe()`, `ax_init_dev()`, `ax_open()`, `ax_close()`.
- PHY/MDIO: `ax_mii_init()`, `ax_mii_probe()`, `ax_handle_link_change()`, `bb_ops`.
- Optional EEPROM access under `CONFIG_AX88796_93CX6`.

Dependencies:
- Platform bus resources, `<net/ax88796.h>` platform data, PHYLIB, mdio-bitbang, optional 93cx6 EEPROM helpers.
- `lib8390.c` via direct inclusion with MMIO accessor macros and register-offset indirection.

Integration role:
- Adapts the generic 8390 datapath to a more modern platform device with PHY management, optional platform IRQ filter, configurable register spacing, and multiple MAC-source options.

Risks:
- Register mapping is heavily platform-data-driven; wrong `reg_offsets`, `dcr_val`, `gpoc_val`, or MAC flags break basic operation.
- `ax_probe()` stores pointer arithmetic (`ax->map2 - ei_local->mem`) into `reg_offset[0x1f]`; this assumes compatible address-space layout.
- Open/close path interleaves PHY, IRQ, and lib8390 core lifecycles; failures must unwind in precise order.
- Like other 8390 drivers, remote DMA routines rely on synchronous polling and `dmaing` conflict flags.

Study notes:
- This file shows the most advanced reuse of the 8390 core in the set: same packet engine, but richer link-management around it.
- Read `ax_initial_setup()` and `ax_init_dev()` together to understand how platform data shapes the hardware view.

## `sources/bpf-next/drivers/net/ethernet/8390/etherh.c`
Purpose: Acorn expansion-card driver for I-cubed EtherH and ANT EtherM 8390-based NICs.

Important symbols/configuration:
- Private data: `struct etherh_priv`, `struct etherh_data`.
- Media/control helpers: `etherh_setif()`, `etherh_getifstat()`, `etherh_set_config()`, `etherh_reset()`.
- Board DMA hooks: `etherh_block_output`, `etherh_block_input`, `etherh_get_header`.
- Probe/remove: `etherh_probe()`, `etherh_remove()`.
- Card descriptors: `etherm_data`, `etherlan500_data`, `etherlan600_data`, `etherlan600a_data`, `etherh_ids[]`.

Dependencies:
- Acorn ecard APIs, platform-specific MEMC/IOC mappings.
- Private inclusion of `lib8390.c`.

Integration role:
- Maps card resources, configures media-selection GPIO/control semantics, installs card-specific remote-DMA accessors, and uses the 8390 core for Rx/Tx/ring logic.
- Supports automedia by toggling between BNC and TP based on link indication.

Risks:
- Media detection/reset logic overloads `ei_local->interface_num` as a flag, which is subtle shared state.
- IRQ behavior differs between NIC-slot and non-NIC-slot cards.
- Remote DMA helpers are word/byte sensitive and manually handle timeouts.
- MAC parsing from expansion-card chunk strings (`etherh_addr`) is format-fragile.

Study notes:
- This driver is a good example of board-specific control-plane complexity layered on an unchanged 8390 datapath.
- The `etherh_data` tables encode most per-card layout differences.

## `sources/bpf-next/drivers/net/ethernet/8390/hydra.c`
Purpose: Zorro-II Hydra Amiganet driver using a private instance of the 8390 core.

Important symbols/configuration:
- Zorro integration: `hydra_zorro_tbl`, `hydra_driver`, `hydra_init_one()`, `hydra_remove_one()`.
- Board constants: `HYDRA_NIC_BASE`, `HYDRA_ADDRPROM`, `NESM_START_PG`, `NESM_STOP_PG`.
- Board hooks: `hydra_reset_8390`, `hydra_get_8390_hdr`, `hydra_block_input`, `hydra_block_output`.

Dependencies:
- Amiga/Zorro APIs, direct memory-mapped NIC RAM, private `lib8390.c` inclusion.

Integration role:
- Minimal board glue: claim memory, read MAC from PROM, provide big-endian/word-mode memory accessors, and hand everything else to the 8390 core.

Risks:
- `hydra_reset_8390()` is effectively a stub (“hw reset not there”), so recovery is limited.
- Shared IRQ `IRQ_AMIGA_PORTS` and direct Zorro memory access make correctness platform-specific.
- Buffer I/O assumes fixed onboard RAM geometry and manual wrap logic.

Study notes:
- Compared with other board drivers, this one is intentionally thin; most logic is in simple memory-copy helpers and registration.

## `sources/bpf-next/drivers/net/ethernet/8390/lib8390.c`
Purpose: generic NS8390 core implementing open/close, transmit, interrupt handling, receive ring draining, overrun recovery, multicast filter programming, stats, and hardware initialization.

Important symbols/configuration:
- Core entry points instantiated/exported by wrappers or direct inclusion: `__ei_open`, `__ei_close`, `__ei_start_xmit`, `__ei_tx_timeout`, `__ei_interrupt`, `__ei_get_stats`, `__ei_set_multicast_list`, `__NS8390_init`, `____alloc_ei_netdev`.
- Key internal routines: `ei_tx_intr`, `ei_tx_err`, `ei_receive`, `ei_rx_overrun`, `NS8390_trigger_send`, `do_set_multicast_list`.
- Messaging: module param `msg_enable`, `default_msg_level`.
- Uses callbacks from `struct ei_device`: reset, block_input/output, header fetch.

Dependencies:
- `8390.h` plus per-translation-unit access macros (`ei_inb`, `ei_outb`, `EI_SHIFT`) and sometimes symbol renaming.
- Linux net stack, IRQ, CRC, alloc_netdev.

Integration role:
- Central packet/ring engine for many legacy drivers; per-board files only provide transport-specific register/memory operations and resource discovery.
- Provides the locking model around the 8390 page register and slow IRQ/device interactions.

Risks:
- Concurrency is explicitly tricky; comments describe custom locking because plain spinlocks/IRQ masking were too slow or deadlock-prone on real hardware.
- Receive and overrun handling depend on strict page-0 assumptions.
- Uses direct inclusion instead of a normal library interface, so compile-time macro environment is part of its ABI.
- Legacy stats API (`struct net_device_stats`) and synchronous remote-DMA assumptions reflect older networking conventions.

Study notes:
- This is the main file to study for subsystem behavior.
- Start with `__NS8390_init()`, then `__ei_start_xmit()`, `__ei_interrupt()`, `ei_receive()`.
- The long locking comment explains many otherwise odd patterns in Tx and IRQ paths.

## `sources/bpf-next/drivers/net/ethernet/8390/mac8390.c`
Purpose: Macintosh Nubus/LC-PDS family driver for several 8390-based cards with card-specific memory access models.

Important symbols/configuration:
- Card classification: `enum mac8390_type`, `mac8390_ident()`, tables `cardname[]`, `word16[]`, `useresources[]`.
- Access-mode detection: `enum mac8390_access`, `mac8390_testio()`, `mac8390_memsize()`.
- Resource setup: `mac8390_rsrc_init()`, `mac8390_device_probe()`, `mac8390_initdev()`.
- Multiple access backends: `sane_*`, `slow_sane_*`, `dayna_*`, plus `word_memcpy_*`.
- Special reset handling: `mac8390_no_reset()`, `interlan_reset()`.

Dependencies:
- Nubus APIs, Macintosh low-level I/O helpers, private `lib8390.c`.

Integration role:
- Detects board vendor/type from Nubus resources, chooses base/register layout and memory accessor strategy, initializes `ei_status`, then uses the 8390 core for packet logic.

Risks:
- Hardware detection is heuristic-heavy: vendor/type tables, memory probing, access-width probing.
- Some cards intentionally avoid 32-bit mode despite passing tests (“overwrite system memory when run at 32 bit” comment for Asante).
- Memory size probing writes test patterns directly into card RAM.
- Reset semantics vary by card, including “reset not supported”.

Study notes:
- This file is primarily about bus/card adaptation, not packet logic.
- `mac8390_initdev()` is the decision center for mapping card type to safe access routines.

## `sources/bpf-next/drivers/net/ethernet/8390/mcf8390.c`
Purpose: ColdFire platform driver for NS8390-based Ethernet devices, with optional odd-offset register mapping.

Important symbols/configuration:
- Low-level access abstraction optionally rewritten under `NE2000_ODDOFFSET`: `NE_PTR`, `NE_DATA_PTR`, `ei_inb/outb/insw/outsw`.
- Board hooks: `mcf8390_reset_8390`, `mcf8390_get_8390_hdr`, `mcf8390_block_input`, `mcf8390_block_output`.
- Init/probe: `mcf8390_init()`, `mcf8390_probe()`, `mcf8390_remove()`.

Dependencies:
- ColdFire-specific header `<asm/mcf8390.h>`, platform resources, private `lib8390.c`.

Integration role:
- Bridges platform memory resources and possibly unusual bus wiring into the standard 8390 core interface.
- Reads station PROM directly, initializes word mode, and registers with generic 8390 netdev ops.

Risks:
- Odd-offset mode rewrites basic register addressing; incorrect platform definitions would corrupt every access.
- Header conversion ends with `hdr->count = cpu_to_le16(hdr->count)`, which is notable and worth double-checking during deeper study because other drivers use `le16_to_cpus()`.
- Like peer drivers, remote DMA is synchronous and timeout-driven.

Study notes:
- Focus first on the `NE2000_ODDOFFSET` access layer; it is the main platform-specific complexity.
- Otherwise this is a conventional 8390 glue driver similar to `apne.c`, but for platform memory instead of PCMCIA I/O.
