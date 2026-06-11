## `sources/bpf-next/drivers/mux/Kconfig`
- **Purpose:** Declares the generic multiplexer subsystem (`MULTIPLEXER`, `MUX_CORE`) and four concrete drivers: I2C `MUX_ADG792A`, SPI `MUX_ADGS1408`, GPIO `MUX_GPIO`, and regmap/MMIO `MUX_MMIO`.
- **Important configuration:** `MUX_CORE` selects `MULTIPLEXER`; driver entries are `tristate` and gated by bus/framework dependencies (`I2C`, `SPI`, `GPIOLIB || COMPILE_TEST`, `OF`, `REGMAP_MMIO`).
- **Dependencies/integration:** This is the build-time entry point for the mux subsystem; other code relies on these symbols to include core and driver objects.
- **Risks:** `MULTIPLEXER` is a hidden bool, so build enablement flows indirectly through `MUX_CORE` and driver symbols; `MUX_MMIO` requires DT/OF-backed configuration and regmap MMIO support.
- **Study notes:** `#mux-control-cells` and `idle-state` mentioned in drivers are not documented here, so DT bindings must be learned from code or external binding docs not present in this subset.

## `sources/bpf-next/drivers/mux/Makefile`
- **Purpose:** Maps Kconfig symbols to object files for the mux subsystem.
- **Important symbols:** `mux-core-objs := core.o`; one object per concrete driver (`adg792a.o`, `adgs1408.o`, `gpio.o`, `mmio.o`).
- **Dependencies/integration:** `CONFIG_MULTIPLEXER` builds `mux-core.o`; individual driver symbols build separate modules or built-ins. This is the concrete link between Kconfig and runtime code.
- **Risks:** `mux-core.o` is keyed off `CONFIG_MULTIPLEXER`, not `CONFIG_MUX_CORE`; build/readers need to remember `MUX_CORE` selects `MULTIPLEXER`.
- **Study notes:** No multi-object driver composition besides the core alias; each driver is self-contained in one source file.

## `sources/bpf-next/drivers/mux/adg792a.c`
- **Purpose:** I2C mux driver for Analog Devices ADG792A/ADG792G triple 4:1 devices, supporting either one parallel 3-pole mux or three independent mux controllers.
- **Important symbols:** Command encoders `ADG792A_DISABLE*`, `ADG792A_MUX*`; `adg792a_write_cmd()` drives SMBus byte-data writes with active-low reset handling; `adg792a_set()` maps mux framework state changes to device commands.
- **Dependencies:** Uses I2C SMBus byte-data, device properties (`#mux-control-cells`, `idle-state`), and mux core APIs (`devm_mux_chip_alloc`, `devm_mux_chip_register`, `mux_control_get_index`).
- **Integration role:** Registers `1` or `3` mux controllers depending on `#mux-control-cells`; consumers then acquire mux controls through the core subsystem.
- **Risks:** Idle-state validation allows `0 ... 4` even though `mux->states = 4`, so state `4` looks suspicious versus the framework’s 0-based range checks. Probe hard-fails if `#mux-control-cells >= 2`. Reset is performed by sending `ADG792A_DISABLE_ALL` with reset asserted.
- **Study notes:** `cells ? 3 : 1` is the key mode switch: nonzero cells means independent controllers, zero means parallel operation.

## `sources/bpf-next/drivers/mux/adgs1408.c`
- **Purpose:** SPI mux driver for ADGS1408 (8:1) and ADGS1409 (dual 4:1 switch represented here as one 4-state mux control).
- **Important symbols:** `ADGS1408_SW_DATA` register, `ADGS1408_DISABLE`, `ADGS1408_MUX(state)` encoding; `adgs1408_spi_reg_write()` is the raw write primitive.
- **Dependencies:** SPI core, device match data (`spi_get_device_match_data`), device properties (`idle-state`), mux core allocation/registration.
- **Integration role:** Exposes a single mux controller whose `states` depends on chip ID from OF/SPI match data.
- **Risks:** Idle-state validation allows `0 ... 7` first, then separately constrains by `mux->states`; correctness depends on chip ID match data being present and accurate. There is no readback or fault recovery beyond write error propagation.
- **Study notes:** Despite ADGS1409 being described as “double 4:1”, this file still allocates a single `mux_chip` controller; visible code does not model two separate muxes.

## `sources/bpf-next/drivers/mux/core.c`
- **Purpose:** Core multiplexer subsystem: allocates/registers mux chips, serializes selection, resolves DT-backed consumers, and provides devres-managed helpers.
- **Important symbols/configuration:** `struct mux_state` binds a consumer to a fixed state; `MUX_CACHE_UNKNOWN` aliases `MUX_IDLE_AS_IS`; subsystem device class is `mux`; public APIs include `mux_chip_alloc/register/free`, `mux_control_select*_delay`, `mux_control_deselect`, `mux_control_get`, `devm_mux_state_get_*`.
- **Dependencies:** Device model, `ida` for mux-chip IDs, DT phandle parsing, semaphore-based per-control locking, devres, ktime/fsleep for settle delays.
- **Integration role:** All concrete mux drivers register through this file; all consumers discover controls/states here via OF properties `mux-controls`, `mux-states`, `mux-control-names`, `mux-state-names`, plus `#mux-*-cells`.
- **Risks:** State validity is enforced centrally (`state < mux->states`); driver-side off-by-one state definitions can surface as runtime bugs. Error recovery on failed select re-applies idle state only when idle is not `AS_IS`. `of_find_mux_chip_by_node()` returns a device ref that callers must drop via `mux_control_put()`.
- **Study notes:** The consumer model has two layers: a raw `mux_control` for arbitrary state changes, and `mux_state` for a prebound state parsed from DT. `subsys_initcall` is used so mux core is ready before consumers/controllers in built-in kernels.

## `sources/bpf-next/drivers/mux/gpio.c`
- **Purpose:** Platform driver implementing mux state selection by driving a GPIO array as a binary selector.
- **Important symbols:** `struct mux_gpio { struct gpio_descs *gpios; }`; `mux_gpio_set()` converts integer state to bit values with `bitmap_from_arr32()` and sends them with `gpiod_multi_set_value_cansleep()`.
- **Dependencies:** GPIOLIB descriptor arrays, optional regulator `"mux"`, device properties (`idle-state`), mux core.
- **Integration role:** Creates one mux controller whose number of states is `BIT(pins)` where `pins = gpiod_count(dev, "mux")`.
- **Risks:** State encoding assumes GPIO order matches desired bit significance. `WARN_ON(pins != mux_gpio->gpios->ndescs)` flags descriptor mismatches but does not abort. Only a single controller is modeled even if hardware fans the same select lines into multiple physical muxes.
- **Study notes:** `idle-state` is optional and only honored if not `MUX_IDLE_AS_IS`; regulator enablement is optional but treated as an operational dependency if present and failing.

## `sources/bpf-next/drivers/mux/mmio.c`
- **Purpose:** Platform driver that models one or more mux controls as writable register bitfields via regmap/regmap_field.
- **Important symbols:** `struct mux_mmio` stores `fields` and suspend/resume `hardware_states`; DT property `mux-reg-masks` encodes `(register, mask)` pairs; `mux_mmio_get/set()` use `regmap_field_read/write`.
- **Dependencies:** OF, regmap, syscon, MMIO resource mapping, mux core, PM noirq hooks.
- **Integration role:** Builds `num_fields = count(mux-reg-masks)/2` independent mux controllers, each derived from a contiguous bitmask. Supports both `mmio-mux` via parent syscon and `reg-mux` via direct MMIO or parent regmap fallback.
- **Risks:** Masks must be contiguous (`GENMASK(msb, lsb)`); sparse masks are rejected. `mux->states = 1 << bits` can overflow for large fields, though visible code does not bound `bits`. Suspend/resume blindly saves/restores current hardware states without reconciling with mux core cached state.
- **Study notes:** `idle-states` is an indexed array parallel to controllers. Driver stores `mux_chip` in `dev_set_drvdata()` specifically for PM callbacks.

## `sources/bpf-next/drivers/net/Kconfig`
- **Purpose:** Top-level network device configuration menu covering net core features, virtual/tunnel devices, bus/class submenus, Xen/VMware/Hyper-V, and test devices.
- **Important configuration:** `NETDEVICES` gates the subtree; `NET_CORE` gates core virtual/tunnel drivers; this file introduces many individual netdev options such as `WIREGUARD`, `OVPN`, `AMT`, `TUN`, `VETH`, `NETKIT`, `NETDEVSIM`, `NET_FAILOVER`.
- **Dependencies/integration:** Pulls in many subordinate Kconfig files via `source`, and defines selected helper symbols (`NETPOLL`, `NET_POLL_CONTROLLER`, `IPVLAN_L3S`, etc.). `AMT` is the visible enable for `drivers/net/amt.c`.
- **Risks:** Some options are tightly coupled to crypto, netfilter, or namespace/tunnel helpers through `select`; incorrect assumptions about implicit dependencies can break minimal configs.
- **Study notes:** `NETDEV_LEGACY_INIT` exists specifically for old ISA-style boot-time probing and is what builds `Space.c`.

## `sources/bpf-next/drivers/net/Makefile`
- **Purpose:** Build manifest for network core and network driver subdirectories/files.
- **Important symbols:** `obj-$(CONFIG_AMT) += amt.o`, `obj-$(CONFIG_NETDEV_LEGACY_INIT) += Space.o`, `obj-$(CONFIG_ARCNET) += arcnet/`; many virtual/tunnel drivers are listed as direct objects or subdirs.
- **Dependencies/integration:** Reflects the split between “Networking Core Drivers” and “Networking Drivers”. ARCNET is built as a subdirectory under `drivers/net/arcnet/`.
- **Risks:** Some directories are always included (`obj-y += phy/`, `pse-pd/`, `mdio/`, `pcs/`) regardless of individual symbols at this level; readers should not assume all net code is symbol-gated here.
- **Study notes:** `IPVTAP` shares the `ipvlan/` directory with `IPVLAN`, hinting some features are co-built from the same subtree.

## `sources/bpf-next/drivers/net/Space.c`
- **Purpose:** Legacy boot-time netdevice configuration and ISA-era Ethernet autoprobing support.
- **Important symbols:** `struct netdev_boot_setup`, static `dev_boot_setup[8]`, `netdev_boot_setup_check()`, `netdev_boot_base()`, boot params `netdev=` and `ether=`, and `ethif_probe2()`/`net_olddevs_init()`.
- **Dependencies:** Netdevice core, init network namespace, `__setup` boot parameter parsing, old ISA probe entry points like `ne_probe` and `cs89x0_probe` behind config guards.
- **Integration role:** Lets legacy drivers read preconfigured IRQ/base/memory settings and triggers old-style probing for `eth0`..`eth7` at boot if `CONFIG_NETDEV_LEGACY_INIT` is enabled.
- **Risks:** Fixed-size setup table (`NETDEV_BOOT_SETUP_MAX 8`) and old probing model are inherently limited. `sprintf(name, "%s%d", prefix, unit)` is safe only because `prefix` is short and `IFNAMSIZ` bounds are assumed by convention.
- **Study notes:** This file is compatibility infrastructure, not modern probe logic; modern buses/drivers should not depend on it.

## `sources/bpf-next/drivers/net/amt.c`
- **Purpose:** Implements the AMT virtual network device and full gateway/relay control/data-plane logic for Automatic Multicast Tunneling, including IGMP/MLD translation, UDP encapsulation, tunnel bookkeeping, and rtnetlink creation.
- **Important symbols/configuration:** `amt_wq`; source/group/tunnel state machines; string tables for status/type/action debugging; RX/TX handlers such as `amt_dev_xmit()`, `amt_rcv()`, `amt_send_*()`; netlink attributes `IFLA_AMT_*`; `amt_link_ops`; device notifier; `late_initcall(amt_init)`.
- **Dependencies:** Deeply tied to IPv4/IPv6 multicast internals, IGMP/MLD parsing, UDP tunnel sockets, GRO cells, rtnetlink, workqueues, RCU, siphash-based tunnel MAC validation, and `uapi/linux/amt.h` / `net/amt.h`.
- **Integration role:** Exposes an `amt` rtnl link kind layered over an Ethernet `stream_dev`. In gateway mode it discovers a relay, requests service, forwards membership updates, and decapsulates multicast data. In relay mode it accepts discovery/request traffic, tracks per-gateway tunnels/groups/sources, generates membership queries, and forwards multicast data selectively.
- **Risks:** This file is state-machine-heavy and concurrency-heavy: RCU lists, delayed works, per-tunnel/group/source timers, and event queues interact extensively. Validation paths are strict but spread across many handlers. Several code points deserve careful auditing: `amt_request_handler()` copies from `tunnel->key` into local `key` before `tunnel->key` is initialized, which looks like dead or suspicious code; `amt_dev_xmit()` increments `tx_dropped` on the `unlock:` path after non-error forwarding cases; MLDv1 leave uses IPv4 source extraction from `ip_hdr(skb)` for a v6 path, which looks inconsistent with nearby IPv6 handling.
- **Study notes:** Best read in layers: rtnl creation/open/stop first, then AMT message send/receive paths, then group/source filter transitions. The large comment blocks map directly to RFC state-transition logic and are the core of multicast membership processing.

## `sources/bpf-next/drivers/net/arcnet/Kconfig`
- **Purpose:** ARCNET feature/configuration menu, split between packet formats and chipset/bus drivers.
- **Important configuration:** `ARCNET` top-level symbol; protocol modules `ARCNET_1201`, `ARCNET_1051`, `ARCNET_RAW`, `ARCNET_CAP`; hardware backends `ARCNET_COM90xx`, `COM90xxIO`, `RIM_I`, `COM20020` plus ISA/PCI/PCMCIA variants.
- **Dependencies/integration:** `ARCNET` depends on `NETDEVICES` and legacy buses; `ARCNET_COM20020` additionally depends on `LEDS_CLASS`.
- **Risks:** Core ARCNET alone is not enough; at least one hardware backend is needed, and protocol modules determine actual encapsulation support.
- **Study notes:** The menu separates link-layer packet formats from hardware chipsets, matching the protocol-map architecture in `arcnet.c`.

## `sources/bpf-next/drivers/net/arcnet/Makefile`
- **Purpose:** Build manifest for ARCNET core, protocol encapsulations, and hardware-specific backends.
- **Important symbols:** `arcnet.o` is built by `CONFIG_ARCNET`; protocol modules include `rfc1201.o`, `rfc1051.o`, `arc-rawmode.o`, `capmode.o`; chipset drivers build separately.
- **Dependencies/integration:** The ARCNET subsystem is modularized around a shared core plus loadable protocol drivers that register into core maps at init.
- **Risks:** Protocol support can be absent even if hardware core is present, leaving only the null protocol behavior until another module is loaded.
- **Study notes:** Build split mirrors the runtime `ArcProto` plugin model.

## `sources/bpf-next/drivers/net/arcnet/arc-rawmode.c`
- **Purpose:** ARCNET “raw mode” encapsulation with no soft headers beyond the hardware ARCNET framing.
- **Important symbols:** `rx()`, `build_header()`, `prepare_tx()`, and `rawmode_proto`; init registers this proto into `arc_proto_map`, `arc_bcast_proto`, and `arc_proto_default`.
- **Dependencies:** ARCNET core interfaces from `arcdevice.h`, SKB allocation, card buffer copy hooks via `lp->hw.copy_*`.
- **Integration role:** Supplies one `ArcProto` implementation for the core’s pluggable protocol map.
- **Risks:** Offset/length calculations depend on ARCNET packet size conventions (`MTU`, `MinTU`, `XMTU`). It defaults unclaimed protocol slots to raw mode during init, which changes fallback behavior globally.
- **Study notes:** RX copies only the available soft-header prefix from the card buffer and reconstructs the rest by a second card read if needed.

## `sources/bpf-next/drivers/net/arcnet/arc-rimi.c`
- **Purpose:** Driver for fully memory-mapped ARCNET RIM I COM90xx cards.
- **Important symbols/configuration:** `arcrimi_probe/found/reset/status/command/copy_*`; module params `node`, `io` (used as shared-memory base), `irq`, `device`; boot param `arcrimi=`.
- **Dependencies:** Memory resource reservation, `ioremap`, IRQ allocation, ARCNET core (`alloc_arcdev`, `arcnet_interrupt`), COM9026 register definitions.
- **Integration role:** Fills `arcnet_local.hw` ops with RIM I-specific implementations and registers one netdevice.
- **Risks:** No autoprobe beyond user-supplied memory/IRQ/node; probe comments explicitly say reset/node-ID discovery are not automatic. Mirror-size detection and memory remapping logic are hardware-specific and failure-prone. `arcrimi_reset()` uses a fake reset write to `-0x800` offset relative to mapped base, so address math is delicate.
- **Study notes:** This is a classic legacy single-device module with one global `my_dev`; not multi-instance friendly in modern terms.

## `sources/bpf-next/drivers/net/arcnet/arcdevice.h`
- **Purpose:** Shared ARCNET subsystem header defining debug controls, packet size/constants, hardware register flags, protocol plugin ABI, per-device private state, and helper macros.
- **Important symbols:** Debug flags `D_*`, `arc_printk`, `TIME`; payload size constants `MTU`, `MinTU`, `XMTU`; `struct ArcProto`; `struct arcnet_local`; hardware op table inside `arcnet_local.hw`; exported core functions like `alloc_arcdev`, `arcnet_open`, `arcnet_interrupt`.
- **Dependencies:** Kernel netdevice, workqueue, interrupt, timing, and ARCNET UAPI types from `linux/if_arcnet.h`.
- **Integration role:** This is the central ABI between ARCNET core, protocol modules, and chipset drivers. Most ARCNET `.c` files in this subset depend on it.
- **Risks:** Many macros directly encode hardware semantics; misuse of `offset` or payload thresholds easily corrupts packet handling. `arcnet_local` is large and shared across many code paths, so field invariants matter.
- **Study notes:** `ArcProto` is the key abstraction: protocol modules only need RX/header/TX callbacks, while hardware drivers fill the nested `hw` ops.

## `sources/bpf-next/drivers/net/arcnet/arcnet.c`
- **Purpose:** ARCNET core driver: protocol map management, generic netdevice setup, open/close, TX path, interrupt handler, RX dispatch, LED trigger support, and shared buffer management.
- **Important symbols:** Global protocol maps `arc_proto_map`, `arc_proto_default`, `arc_bcast_proto`, `arc_raw_proto`; `alloc_arcdev/free_arcdev`; `arcnet_open/close/send_packet/timeout/interrupt`; internal helpers `get_arcbuf`, `release_arcbuf`, `go_tx`, `arcnet_rx`.
- **Dependencies:** `arcdevice.h`, COM9026 definitions, netdevice core, timers, workqueues, LED triggers, module refcounting.
- **Integration role:** Hardware drivers provide low-level `hw` ops and register devices using `alloc_arcdev`; protocol modules register `ArcProto` instances that this file invokes for build/RX/TX continuation/ack.
- **Risks:** Concurrency is hand-managed with spinlocks plus an atomic buffer lock; comments note assumptions about IRQ context and queue ownership. Interrupt handling is dense and mixes TX/RX/reconfiguration/reset paths. The protocol default can be mutated by whichever protocol module loads last, so runtime behavior depends on module ordering.
- **Study notes:** Read this file together with `arcdevice.h`; the core architecture is “hardware backend + protocol plugin” rather than one monolithic driver.

## `sources/bpf-next/drivers/net/arcnet/capmode.c`
- **Purpose:** ARCNET CAP mode encapsulation that carries a userspace-visible cookie and generates ACK/status packets back up the stack after transmit.
- **Important symbols:** `rx()`, `build_header()`, `prepare_tx()`, `ack_tx()`, and `capmode_proto`; received ACKs use protocol byte `0`.
- **Dependencies:** ARCNET core protocol API and SKB handling; relies on `lp->outgoing.skb` from the core TX path for ACK generation.
- **Integration role:** Another `ArcProto` implementation, intended for applications that need transmit-status feedback and a 4-byte cookie.
- **Risks:** The RX/TX logic manually shuffles bytes around the extra cookie field, so layout assumptions are fragile. `capmode_proto.suffix` is `'r'`, the same as raw mode in visible code, which may be intentional or may complicate debugging/identification.
- **Study notes:** Unlike raw mode, this protocol meaningfully uses `ack_tx()` and keeps `lp->outgoing.proto` active until the acknowledgment packet is synthesized.

## `sources/bpf-next/drivers/net/arcnet/com20020-isa.c`
- **Purpose:** ISA bus driver for COM20020 ARCNET cards.
- **Important symbols/configuration:** `com20020isa_probe()`; module params `node`, `io`, `irq`, `device`, `timeout`, `backplane`, `clockp`, `clockm`; boot param `com20020=`.
- **Dependencies:** IO port reservation, optional IRQ autoprobe, shared COM20020 helpers from `com20020.h`, ARCNET core device allocation.
- **Integration role:** Allocates one ARCNET netdevice, installs `com20020_netdev_ops`, populates hardware tuning fields in `arcnet_local`, and defers most chipset-specific setup to `com20020_found()`.
- **Risks:** No full autoprobe for base address; users must supply I/O base. IRQ autoprobing is timing-sensitive legacy logic. Cleanup is manual/global with single `my_dev`.
- **Study notes:** This file is mostly bus glue around the shared COM20020 implementation, not the actual chipset state machine.

## `sources/bpf-next/drivers/net/arcnet/com20020-pci.c`
- **Purpose:** PCI bus driver for COM20020-based ARCNET cards, including several vendor/card variants with per-card channel maps, LEDs, rotary IDs, and one- or two-port layouts.
- **Important symbols/configuration:** `com20020pci_probe/remove`; card metadata structs `com20020_pci_card_info`; LED helpers `led_tx_set`, `led_recon_set`; sysfs `backplane_mode`; large `pci_device_id` table mapping to different card-info profiles.
- **Dependencies:** PCI core, I/O BAR resource management, LED classdev, ARCNET core, shared COM20020 helpers and private structs from `com20020.h`.
- **Integration role:** Enumerates one or more ARCNET netdevices per PCI function, configures per-channel BAR offsets and card flags, registers LEDs/sysfs state, and uses `com20020_found()` for core registration.
- **Risks:** Multi-device cleanup is list-based and partially devm-managed; probe failures rely on `com20020pci_remove()` for rollback. Device naming can be altered by rotary switch logic. Hardware behavior varies significantly by `card_info_*` entry.
- **Study notes:** This file is best understood as a declarative hardware matrix plus a generic per-channel bring-up loop; most chipset behavior is delegated to shared COM20020 code not shown here.
