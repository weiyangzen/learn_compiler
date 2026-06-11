## `sources/bpf-next/include/linux/mfd/wm97xx.h`
Purpose: tiny platform-data header for WM97xx MFD clients. It exposes the bundle a child driver needs from the parent/core.

Important symbols: `struct wm97xx_platform_data` carries `ac97`, `regmap`, and optional `batt_pdata`. All other types are forward-declared, so this header is intentionally dependency-light.

Dependencies/integration: ties MFD child devices to ALSA AC97 (`struct snd_ac97`), register access (`struct regmap`), and battery-specific pdata. Consumers must include fuller type definitions elsewhere before dereferencing.

Risks: this is an ABI-like struct between kernel subsystems; field order/name changes will break out-of-tree users and platform glue. Ownership/lifetime rules are not encoded here, so callers must ensure the pointed objects outlive users.

Study notes: useful as a pattern for Linux platform-data headers that avoid include bloat through forward declarations.

## `sources/bpf-next/include/linux/mhi.h`
Purpose: primary host-side public API for the MHI bus, defining controller/device/driver objects, configuration tables, state enums, and transfer/power-management entry points.

Important symbols/configuration:
- Core enums define callback reasons (`enum mhi_callback`), transfer flags, device/channel types, execution environments, MHI states, event-ring data types, and doorbell burst modes.
- `struct mhi_channel_config`, `struct mhi_event_config`, and `struct mhi_controller_config` are static configuration inputs for controller registration.
- `struct mhi_controller` is the central host controller object with MMIO bases, firmware/rddm image state, channel/event/context tables, PM state, locks, workqueues, and controller callbacks.
- `struct mhi_device`, `struct mhi_driver`, `struct mhi_result`, `struct mhi_buf`, and `struct image_info` define bus-facing device/driver and buffer contracts.

Dependencies: pulls in generic kernel device, DMA, skb, locking, waitqueue, workqueue, and slab types. It forward-declares internal MHI ring/context objects, so the header is both public API and an interface boundary to hidden implementation.

Integration role:
- Bus/controller lifecycle: `mhi_alloc_controller`, `mhi_register_controller`, `mhi_prepare_for_power_up`, `mhi_sync_power_up`, `mhi_power_down`, suspend/resume helpers.
- Client driver lifecycle: `__mhi_driver_register`, `mhi_driver_unregister`, `module_mhi_driver`.
- Data path: `mhi_prepare_for_transfer`, `mhi_queue_buf`, `mhi_queue_skb`, queue fullness/free-desc queries.
- Recovery/debug path: RDDM download, forced RDDM mode, SOC reset, exec-env/state queries.

Risks:
- `struct mhi_controller` is large and callback-heavy; partial initialization bugs are likely catastrophic.
- Several fields are marked “required” only in comments, so validation must happen in implementation, not via types.
- Locking/PM state (`pm_mutex`, `pm_lock`, atomics, waitqueue, transition lists) suggests concurrency hazards around power transitions and ring access.
- `struct image_info` uses a flexible array with `__counted_by(entries)`; mismatched allocation sizes would be memory-corrupting.

Study notes: this header is the authoritative map of host-side MHI responsibilities. Read it alongside controller registration and PM implementation to understand which callbacks are mandatory versus optional.

## `sources/bpf-next/include/linux/mhi_ep.h`
Purpose: endpoint-side counterpart to `mhi.h`, exposing the MHI endpoint controller/device/driver API.

Important symbols/configuration:
- `MHI_EP_DEFAULT_MTU` gives a default receive sizing hint.
- `struct mhi_ep_channel_config` and `struct mhi_ep_cntrl_config` define endpoint channel/controller setup.
- `struct mhi_ep_buf_info` describes host/endpoint transfer buffers plus async completion callback hooks.
- `struct mhi_ep_cntrl` is the endpoint controller state: MMIO, cached host contexts, doorbell info, locks, workqueues, slab caches, transport callbacks, and state fields.
- `struct mhi_ep_device` and `struct mhi_ep_driver` mirror the host-side bus model.

Dependencies: includes `linux/mhi.h`, so endpoint code reuses shared MHI enums and result structures. Also depends on DMA direction and skbuff.

Integration role:
- Registration: `mhi_ep_register_controller`, `mhi_ep_unregister_controller`, `__mhi_ep_driver_register`.
- Lifecycle: `mhi_ep_power_up`, `mhi_ep_power_down`.
- Data path: `mhi_ep_queue_is_empty`, `mhi_ep_queue_skb`.
- Transport abstraction: controller-provided `raise_irq`, mapping, sync/async read/write callbacks bridge endpoint core to actual bus hardware.

Risks:
- Host context caches (`ch_ctx_cache`, `ev_ctx_cache`, `cmd_ctx_cache`) and corresponding host physical addresses imply tight coupling to MHI layout correctness.
- Async callbacks in `mhi_ep_buf_info` mean completion ordering and buffer lifetime are critical.
- Fixed `chdb[4]` suggests an assumption about doorbell interrupt slots that callers must honor.

Study notes: compared with `mhi.h`, this header shows how the endpoint stack needs explicit host-memory read/write primitives instead of direct local ownership of the rings.

## `sources/bpf-next/include/linux/micrel_phy.h`
Purpose: register/ID constant header for Micrel/Microchip Ethernet PHY drivers.

Important symbols/configuration:
- OUI and PHY ID macros (`MICREL_OUI`, `PHY_ID_*`) identify supported parts, including shared-ID caveats and undocumented variants.
- `MICREL_PHY_*` `dev_flags` bits expose board/driver quirks like 50 MHz clocking and errata handling.
- KSZ9021 extended-register constants and KSZ886X BMCR/control-register bit definitions provide symbolic access to vendor registers.

Dependencies/integration: pure macro header; meant to be included by PHY drivers and board code that compare IDs or manipulate vendor-specific registers.

Risks:
- Several IDs intentionally alias multiple chips; probe logic must not over-assume exact silicon from ID alone.
- Vendor register page/bit definitions are easy to misuse if caller does not switch the correct register space first.

Study notes: this is mostly a hardware taxonomy and register map fragment, not logic. Treat it as the canonical naming source for Micrel PHY constants.

## `sources/bpf-next/include/linux/microchipphy.h`
Purpose: vendor-specific register definitions for Microchip LAN88xx/LAN78xx PHY families.

Important symbols/configuration:
- Interrupt mask/status register addresses and per-bit definitions (`LAN88XX_INT_MASK*`, `LAN88XX_INT_STS*`).
- Extended page access constants and mode control bits for MDI/MDIX selection.
- MMD register numbers for chip ID/revision and LAN78xx embedded PHY LED/control registers.
- DSP/test-register access constants (`LAN88XX_EXT_PAGE_ACCESS_TR`, `*_TR_*`) and Ardennes-specific PHY config bit.

Dependencies/integration: macro-only companion header for Microchip PHY drivers; callers are expected to know MDIO/MMD/page-selection sequencing.

Risks:
- The suffix `_` naming style mirrors datasheet bits, but makes accidental typo/readability issues more likely.
- Mixed page spaces and MMD spaces mean wrong access path can silently hit the wrong register.
- `LAN88XX_INT_MASK_RX__ER_` vs `LAN88XX_INT_STS_RX_ER_` spelling mismatch is notable and worth checking when grepping users.

Study notes: combine this with PHY driver code to see which bits are latched/cleared-on-read versus configuration-only.

## `sources/bpf-next/include/linux/migrate.h`
Purpose: core memory-migration API surface for page/folio migration, movable driver pages, and device/NUMA migration helpers.

Important symbols/configuration:
- Callback typedefs `new_folio_t` and `free_folio_t` parameterize migration target allocation/freeing.
- `struct movable_operations` defines the driver-facing contract for isolating, migrating, and putting back movable pages.
- Under `CONFIG_MIGRATION`, exports folio/page migration helpers, movable-ops registration, hugepage helpers, and device migration APIs.
- `MIGRATE_PFN_*` flags plus `migrate_pfn_to_page()`/`migrate_pfn()` encode PFN+metadata for device migration APIs.
- `struct migrate_vma` packages HMM/device-memory migration over a VMA range.

Dependencies: depends on MM core headers, mempolicy, hugetlb, folios/pages, VMAs, and conditional config gates (`CONFIG_MIGRATION`, `CONFIG_NUMA_BALANCING`).

Integration role:
- Generic migration path: `migrate_pages`, `migrate_folio`, `alloc_migration_target`.
- Driver-owned movable pages: `set_movable_ops`, `isolate_movable_ops_page`.
- NUMA balancing fallback hooks: `migrate_misplaced_folio_prepare`, `migrate_misplaced_folio`.
- Device/private memory: `migrate_vma_setup/pages/finalize`, `migrate_device_*`.

Risks:
- The header embeds many stubbed fallback implementations returning `-ENOSYS`/`-EAGAIN`; callers must handle both compile-time and runtime feature absence.
- `movable_operations` comments explicitly mention use of `page->lru`; driver misuse can corrupt core VM bookkeeping.
- PFN encoding reserves only certain low bits; any future flag expansion is architecture-sensitive, as the PAE comment notes.

Study notes: the comments are unusually rich and define behavioral contracts more than the prototypes do. They are essential for understanding retriable vs permanent migration failures.

## `sources/bpf-next/include/linux/migrate_mode.h`
Purpose: small enum header separating migration modes and migration reasons from the larger migration API.

Important symbols:
- `enum migrate_mode`: `MIGRATE_ASYNC`, `MIGRATE_SYNC_LIGHT`, `MIGRATE_SYNC`.
- `enum migrate_reason`: classification for compaction, memory failure, hotplug, syscall/cpuset, mbind, NUMA balancing, demotion, DAMON, etc.

Dependencies/integration: included by migration code and headers such as `migrate.h`; `MR_TYPES` also sizes the `migrate_reason_names` array there.

Risks: reason ordering is ABI-like inside the kernel for stats/debug arrays. New reasons must keep `MR_TYPES` last.

Study notes: useful to read first before `migrate.h`, since it clarifies the semantic difference between migration “mode” and “reason”.

## `sources/bpf-next/include/linux/mii.h`
Purpose: common MII helper API for Ethernet drivers using MDIO/MII-compatible PHYs.

Important symbols/configuration:
- `struct mii_if_info` wraps PHY address/masks, duplex/autoneg flags, the owning `net_device`, and MDIO read/write callbacks.
- External helpers cover link checks, restart autoneg, ethtool getters/setters, GMII support probing, media checks, and generic ioctl handling.
- Inline translators convert between MII register bits and ethtool/linkmode representations for 10/100/1000T and 1000Base-X.
- Flow-control helpers: `mii_advertise_flowctrl()` and `mii_resolve_flowctrl_fdx()`.
- `mii_bmcr_encode_fixed()` encodes fixed speed/duplex into BMCR.

Dependencies: uses networking types from `linux/if.h`, `linux/linkmode.h`, and UAPI MII constants. The inline helpers are pure bit-translation logic.

Integration role: lets older/simple MAC drivers implement PHY management without phylib-specific abstractions, especially for ioctl and ethtool compatibility.

Risks:
- Many helpers assume particular interpretation of MII registers; e.g. `mii_nway_result()` hardcodes an IEEE 802.3u priority order with a stated 100T4 exception.
- `if_mii()` directly casts `ifreq` storage; callers must ensure the ioctl command actually carries `mii_ioctl_data`.
- Mixed old `ethtool_cmd` and newer `ethtool_link_ksettings` APIs indicate compatibility layering that can be easy to misuse.

Study notes: this header is a compact atlas of legacy Ethernet advertisement bit translations. It is often the easiest place to confirm how MII and ethtool bitmaps correspond.

## `sources/bpf-next/include/linux/mii_timestamper.h`
Purpose: abstraction for hardware packet timestamping devices reachable over MII/PHY-related buses.

Important symbols/configuration:
- `struct mii_timestamper` is the callback vtable for RX/TX timestamp requests, hwtstamp ioctl handling, link-state notifications, and ethtool timestamp capability reporting.
- `struct mii_timestamping_ctrl` is the controller-side interface that discovers/releases per-port timestamper instances.
- Registration APIs exist in two layers: controller registration and consumer registration by DT node/port.

Dependencies: device model, ethtool, skbuff, net_tstamp, and `struct phy_device`. Feature is gated by `CONFIG_NETWORK_PHY_TIMESTAMPING`.

Integration role: lets PHY drivers embed a `mii_timestamper`, while non-PHY timestamping hardware can supply one indirectly through a controller’s `probe_channel()` callback.

Risks:
- RX/TX callbacks hand ownership/timing obligations to the timestamper implementation; failure to complete via `netif_rx()` or `skb_complete_tx_timestamp()` will leak semantics to upper layers.
- Config-off stubs return `-EOPNOTSUPP` or `NULL`; users must not treat registration success as unconditional.

Study notes: the comments clearly separate PHY-embedded versus controller-provided timestamper models, which is the main architectural point of the header.

## `sources/bpf-next/include/linux/min_heap.h`
Purpose: generic min-heap utility for kernel code, with both inline fast paths and out-of-line function declarations.

Important symbols/configuration:
- `MIN_HEAP_PREALLOCATED`/`DEFINE_MIN_HEAP` generate typed heap structs containing `nr`, `size`, `data`, and optional embedded storage.
- `struct min_heap_callbacks` provides a `less` comparator and optional custom `swp`.
- Inline APIs cover init, peek, full, sift up/down, heapify, pop, pop-push, push, and delete; macro wrappers preserve type information.
- Internal swap helpers choose between 64-bit, 32-bit, byte-wise, or user-provided swap based on alignment and size.

Dependencies: `linux/bug.h`, `string.h`, `types.h`; relies on GNU C extensions like `typeof`, pointer arithmetic on `void *`, and `container_of`.

Integration role: gives subsystems a reusable heap implementation without committing to a single element type or comparator.

Risks:
- The inline code assumes `heap->data` element layout exactly matches the typed wrapper macros; misuse with manually built structs will break.
- `WARN_ONCE` only diagnoses empty/full misuse; it does not prevent logical corruption after bad comparators or inconsistent swap functions.
- `parent()` and sift logic operate on byte offsets for performance; this is compact but harder to audit than index-based code.
- `void *` arithmetic is a GNU extension, acceptable in kernel C but not portable beyond it.

Study notes: the API is intentionally split between typed macro frontends and an erased `min_heap_char` backend. Understanding that pattern is key to reading users.

## `sources/bpf-next/include/linux/minmax.h`
Purpose: kernel-safe `min`/`max`/`clamp` macro suite with single-evaluation behavior and compile-time signedness checking.

Important symbols/configuration:
- Internal machinery: `__sign_use`, `__is_nonneg`, `__types_ok`, `__careful_cmp`, and `__careful_clamp` enforce type compatibility while preserving value semantics.
- Public helpers: `min`, `max`, `umin`, `umax`, `min3`, `max3`, `min_t`, `max_t`, `clamp`, `clamp_t`, `clamp_val`, `min_array`, `max_array`, `swap`, `in_range`.
- Legacy “unsafe” helpers remain at bottom: `MIN`, `MAX`, `MIN_T`, `MAX_T`.

Dependencies: build-bug/compiler/type helpers and GNU C features such as `typeof`, statement expressions, and `__UNIQUE_ID`.

Integration role: ubiquitous utility header used across kernel code to avoid common C macro hazards and subtle signed/unsigned bugs.

Risks:
- The safety model is subtle; some mixed signed/unsigned cases are intentionally rejected even when numerically harmless.
- `min_array`/`max_array` require non-empty arrays but cannot enforce that at compile time.
- The documentation explicitly warns not to blindly replace traditional range checks with `in_range()` because overflow behavior differs.

Study notes: this header is mostly metaprogramming. The opening comment explains the design constraints and is worth keeping in mind when deciphering compiler errors from these macros.

## `sources/bpf-next/include/linux/misc/keba.h`
Purpose: definitions for KEBA auxiliary devices representing on-board controllers/peripherals.

Important symbols/configuration:
- One struct per child type: `keba_i2c_auxdev`, `keba_spi_auxdev`, `keba_fan_auxdev`, `keba_batt_auxdev`, `keba_uart_auxdev`.
- Each embeds `struct auxiliary_device` plus the resources needed by the child: MMIO `struct resource`, optional probe tables (`i2c_board_info`/`spi_board_info`), and UART IRQ.

Dependencies: auxiliary bus, resource handling, and forward-declared board-info structs from I2C/SPI subsystems.

Integration role: likely used by a KEBA parent driver to instantiate typed auxiliary children without repeating boilerplate resource containers.

Risks:
- Probe-table pointers are mutable, not `const`; ownership and lifetime need to be managed carefully by the parent.
- This is a shared layout between parent and child drivers, so field changes ripple across multiple modules.

Study notes: good example of auxiliary-bus composition using thin per-function carrier structs.

## `sources/bpf-next/include/linux/misc_cgroup.h`
Purpose: API for the miscellaneous cgroup controller that tracks limited host resources not covered by dedicated controllers.

Important symbols/configuration:
- `enum misc_res_type` is config-dependent and currently covers SEV/SEV-ES and TDX capacities when enabled, ending with `MISC_CG_RES_TYPES`.
- Under `CONFIG_CGROUP_MISC`, `struct misc_res` tracks `max`, `watermark`, `usage`, and event counters.
- `struct misc_cg` embeds `cgroup_subsys_state`, event files, and a `res[]` array indexed by resource type.
- APIs: `misc_cg_set_capacity`, `misc_cg_try_charge`, `misc_cg_uncharge`, plus small helpers `css_misc`, `get_current_misc_cg`, `put_misc_cg`.

Dependencies: cgroup core when enabled, atomic64, current task CSS lookup. Without config, all interfaces degrade to no-op/success or `NULL`.

Integration role: lets subsystems charge resource usage against the current or specified misc cgroup and export events to cgroupfs.

Risks:
- The enum is build-config-sensitive; code persisting or externally exposing raw indices would be fragile.
- Stubbed-out no-op behavior under `!CONFIG_CGROUP_MISC` means callers must not assume charging actually enforces anything.
- `get_current_misc_cg()` increments a reference; missing `put_misc_cg()` would leak CSS refs.

Study notes: the public API is intentionally tiny; most policy and file operations are hidden elsewhere. This header mostly shows how subsystems should participate.

## `sources/bpf-next/include/linux/miscdevice.h`
Purpose: generic misc character-device registration API plus reserved static minor assignments.

Important symbols/configuration:
- Large list of well-known fixed minors and `MISC_DYNAMIC_MINOR` policy.
- `struct miscdevice` carries minor, name, `file_operations`, device-model links, sysfs groups, optional node name, and mode.
- Registration helpers: `misc_register`, `misc_deregister`, `builtin_misc_device`, `module_misc_device`, `MODULE_ALIAS_MISCDEV`.

Dependencies: major/minor definitions, list/device/types. Designed for simple char devices that do not justify a dedicated major.

Integration role: one-stop lightweight char-device plumbing for many unrelated drivers.

Risks:
- Fixed minors are administratively managed; reusing one incorrectly causes device-node conflicts.
- `MISC_DYNAMIC_MINOR` still occupies the same major with a large dynamic space; user-visible device naming becomes important.
- The header does not encode lifetime rules around `this_device` and `groups`; driver teardown must synchronize properly.

Study notes: the comments explain the minor-space policy clearly; that matters when deciding static vs dynamic registration.

## `sources/bpf-next/include/linux/mlx4/cmd.h`
Purpose: command interface definitions for Mellanox `mlx4` devices, including firmware opcodes, mailbox handling, and higher-level command wrappers.

Important symbols/configuration:
- Large opcode enums for initialization, memory/TPT/EQ/CQ/SRQ/QP, multicast, Ethernet, virtualization, debug, stats, and congestion-control commands.
- Timing classes, mailbox size/alignment, port-op modifiers, command transport mode (`WRAPPED` vs `NATIVE`).
- `enum mlx4_rx_csum_mode`, `struct mlx4_config_dev_params`, congestion-control enums, `struct mlx4_cmd_mailbox`.
- Core entry points: `__mlx4_cmd`, convenience wrappers `mlx4_cmd`, `mlx4_cmd_box`, `mlx4_cmd_imm`, mailbox alloc/free, and many VF/admin helpers.

Dependencies: DMA mapping, netlink VF stats/types, `mlx4/device.h`, netdevice. This is a control-plane companion to the larger device header.

Integration role: encapsulates the firmware command mailbox ABI and exposes targeted helpers for SR-IOV, counters, port config retrieval, and communication-channel events.

Risks:
- Opcode numbers are a firmware ABI; any mismatch with device generation or transport mode is fatal.
- `mlx4_cmd_box()` passes `out_param` by value into `__mlx4_cmd`; callers must already have a DMA/mailbox address, not a host pointer.
- Timeouts are command-class dependent but represented as raw `unsigned long`, leaving policy to callers.

Study notes: read this together with `mlx4/device.h` and the firmware command implementation to understand which commands are mailbox-based versus immediate-return.

## `sources/bpf-next/include/linux/mlx4/cq.h`
Purpose: `mlx4` completion-queue layout and CQ doorbell helpers.

Important symbols/configuration:
- Hardware CQE structs: `mlx4_cqe`, `mlx4_err_cqe`, `mlx4_ts_cqe`.
- Bit definitions for CQE ownership, opcode, status/syndromes, VLAN/tunnel flags, and moderation limits.
- Inline helpers `mlx4_cq_arm()` and `mlx4_cq_set_ci()` update doorbell records and MMIO doorbells.
- Prototypes for `mlx4_cq_modify()` and `mlx4_cq_resize()`.

Dependencies: `mlx4/device.h` for `struct mlx4_cq`, `mlx4/doorbell.h` for 64-bit doorbell writes, endian types, and Ethernet constants.

Integration role: sits on the hot path of interrupt moderation and completion consumption. The inline arm/set-ci helpers are performance-sensitive MMIO primitives.

Risks:
- `mlx4_cq_arm()` relies on correct memory ordering: host memory DB write before PCI MMIO, enforced by `wmb()`.
- CQE field packing is hardware ABI; misinterpreting `owner_sr_opcode` or status bits will corrupt completion handling.
- Doorbell writes require correct locking on 32-bit systems through the passed `doorbell_lock`.

Study notes: the CQE structs are concise but dense. Mapping each field to a firmware/HCA manual is usually necessary when debugging low-level receive or error-completion issues.

## `sources/bpf-next/include/linux/mlx4/device.h`
Purpose: central `mlx4` device-model, capability, resource, event, and firmware-ABI header. It is the main shared contract across the `mlx4` driver stack.

Important symbols/configuration:
- Device/global constants for MSIX sizing, ports, reserved QKEYs, QP regions, capability flags, steering modes, tunnel offload modes, event types, opcodes, and permissions.
- Core resource/data structs: `mlx4_caps`, `mlx4_phys_caps`, `mlx4_dev`, `mlx4_dev_persistent`, `mlx4_buf`, `mlx4_mtt`, `mlx4_db`, `mlx4_hwq_resources`, `mlx4_mr`, `mlx4_mw`, `mlx4_uar`, `mlx4_bf`, `mlx4_cq`, `mlx4_qp`, `mlx4_srq`, address-vector types, counter structs, EQE structs, and many flow-steering rule encodings.
- Large function surface for PD/UAR/MTT/MR/CQ/QP/SRQ allocation, port init/config, multicast/unicast steering, counters, GUID/pkey helpers, slave/port mapping, clock, WoL, VXLAN/ROCE settings, and firmware register access.
- Numerous inline helpers classify device role (`master/slave/mfunc/bonded`), QP reservation rules, buffer offsets, reserved UAR math, and steering-mode formatting.

Dependencies: PCI, auxiliary bus, completion, radix tree, CPU rmap, crash dump, refcount, timecounter, and several Mellanox-specific companion headers. It is deeply intertwined with both Ethernet and RDMA sides.

Integration role:
- Defines the software mirror of the HCA resource model.
- Encodes firmware ABI structures for EQEs, AVs, counters, flow rules, PTYS register access, and capabilities.
- Serves as the cross-module API for core, netdev, and RDMA pieces of `mlx4`.

Risks:
- Very large surface area means many fields are effectively ABI between internal modules; silent layout changes are dangerous.
- Capability flags span multiple enums and bit widths; using the wrong flag family (`flags` vs `flags2` vs `bmme_flags`) is easy.
- Many arrays are 1-based on port index (`[MLX4_MAX_PORTS + 1]`), a classic source of off-by-one mistakes.
- The header mixes software resource bookkeeping with exact packed hardware structures, so endian/packing errors are high impact.

Study notes: this file is the best high-level map of `mlx4`. A productive reading order is capabilities -> resource structs -> event structs -> helper APIs.

## `sources/bpf-next/include/linux/mlx4/doorbell.h`
Purpose: low-level `mlx4` doorbell write abstraction, including 32-bit locking differences.

Important symbols/configuration:
- Doorbell offsets: `MLX4_SEND_DOORBELL`, `MLX4_CQ_DOORBELL`.
- Architecture-dependent macros to declare/init/get a doorbell lock.
- `mlx4_write64()` performs atomic 64-bit MMIO on 64-bit systems or a lock-protected pair of 32-bit writes on 32-bit systems.

Dependencies: `linux/io.h`, endian types, and optional `spinlock_t` from users of the API.

Integration role: shared by CQ/QP send/arm paths that need ordered 64-bit doorbell writes to the HCA.

Risks:
- Correctness on 32-bit depends on callers actually passing the shared doorbell lock returned by the macros.
- The implementation uses raw MMIO writes directly; ordering and serialization are the caller’s responsibility beyond the local lock.

Study notes: this header is small but performance-critical. It explains why higher-level `mlx4` helpers thread a `doorbell_lock` through their interfaces.

## `sources/bpf-next/include/linux/mlx4/driver.h`
Purpose: public driver-core helpers for `mlx4` auxiliary drivers and event notifiers.

Important symbols/configuration:
- `MLX4_ADEV_NAME` names the auxiliary device family.
- `enum mlx4_dev_event` enumerates catastrophic error, port up/down/reinit, port-management, and slave lifecycle notifications.
- `struct mlx4_adrv` wraps `struct auxiliary_driver` with protocol and flags.
- APIs: auxiliary driver register/unregister, event notifier register/unregister, devlink port lookup.

Dependencies: devlink, auxiliary bus, notifier chains, and `mlx4/device.h`.

Integration role: lets protocol-specific upper layers bind as auxiliary drivers to the `mlx4_core` device and receive asynchronous core events.

Risks:
- Event ordering/locking semantics are not described here; notifier users must inspect implementation before doing heavy work in callbacks.
- `protocol` is an `enum mlx4_protocol` from `device.h`; mismatches here decide which function block binds.

Study notes: this is the narrow extension surface for code outside the immediate core resource-management layer.

## `sources/bpf-next/include/linux/mlx4/qp.h`
Purpose: `mlx4` queue-pair state machine, context layout, WQE segment definitions, RSS context, and QP manipulation APIs.

Important symbols/configuration:
- QP optional-parameter masks, states, transport types, path-migration states, and various control bits.
- RSS definitions and `struct mlx4_rss_context`.
- Address-path structs `mlx4_qp_path` and huge hardware context structs `mlx4_qp_context` / `mlx4_update_qp_context`.
- WQE segment structs for control, datagram, LSO, bind/FMR/local invalidation, remote address, atomic, data, and inline payload.
- Update-attribute enums and `struct mlx4_update_qp_params`.
- APIs: lookup, update, modify, query, ready transition, remove, entropy calculation, refcount put.

Dependencies: `mlx4/device.h`, Ethernet constants, endian types. This header is tightly coupled to firmware QP context layout.

Integration role:
- Defines the exact in-memory command payloads used to create/modify QPs.
- Encodes send/receive work request segment layouts used by upper layers and low-level posting code.
- Supports Ethernet-specific features such as VLAN control, RSS, source checks, rate limiting, and QoS vport metadata.

Risks:
- Packed bit semantics are dense: several bits are reused depending on transport or opcode context.
- Context fields are exact hardware ABI, so padding/endian mistakes are fatal.
- `MLX4_WQE_CTRL_*` includes overlapping numeric values used in different contexts; readers must interpret them relative to segment/opcode.
- Many update masks are offset from bit 32, reflecting firmware protocol rather than C-idiomatic style.

Study notes: if studying data path mechanics, this is one of the most important `mlx4` headers. Trace from `mlx4_qp_context` to WQE segment structs to completion handling.

## `sources/bpf-next/include/linux/mlx4/srq.h`
Purpose: minimal SRQ-specific companion header for `mlx4`.

Important symbols:
- `struct mlx4_wqe_srq_next_seg` defines the linked-list next pointer format in SRQ WQEs.
- `mlx4_srq_lookup()` returns an SRQ object by SRQN.

Dependencies/integration: relies on `struct mlx4_dev`/`struct mlx4_srq` from broader `mlx4` headers. It is a thin specialization rather than a standalone interface.

Risks: hardware layout struct has almost no self-description beyond field names; users must preserve exact format.

Study notes: this header is intentionally tiny because most SRQ resource management lives in `mlx4/device.h`.

## `sources/bpf-next/include/linux/mlx5/cq.h`
Purpose: `mlx5` completion-queue core API, CQ state, moderation/resize controls, and CQE decoding helpers.

Important symbols/configuration:
- `struct mlx5_core_cq` stores CQN, DB records, refcount/free completion, vector/IRQ, callbacks, consumer state, tasklet context, reset notification hooks, and EQ binding.
- CQE syndrome/opcode enums and CQ modify masks/opmods.
- `struct mlx5_cq_modify_params` describes different modify modes, currently mostly resize/moderation plumbing.
- `cqe_sz_to_mlx_sz()`, `mlx5_cq_set_ci()`, `mlx5_cq_arm()`, `mlx5_cq_hold()`, `mlx5_cq_put()` are core inline helpers.
- APIs cover create/destroy/query/modify CQ, moderation, tasklet enqueueing, and debug hooks.

Dependencies: `linux/mlx5/driver.h`, refcount, completion, EQ/CQE types from `mlx5/device.h` transitively, and doorbell MMIO helpers via included stack.

Integration role: central CQ object used across `mlx5` subsystems; it abstracts command-based CQ lifecycle and fast-path arm/CI updates.

Risks:
- Like `mlx4`, CQ doorbell ordering relies on explicit `wmb()`.
- `mlx5_write64()` does not lock on 32-bit; callers must ensure serialization externally.
- Refcount/free completion means lifetime bugs can deadlock teardown or use-after-free callback paths.

Study notes: compared with `mlx4/cq.h`, this header shifts more policy into the common `mlx5_core_cq` object and less into raw hardware-only structs.

## `sources/bpf-next/include/linux/mlx5/device.h`
Purpose: massive `mlx5` core hardware/firmware ABI header defining field-access macros, capability-query macros, command/event structures, CQEs, WQEs, and many protocol constants.

Important symbols/configuration:
- Bitfield access macro family (`MLX5_SET`, `MLX5_GET`, `MLX5_ADDR_OF`, 16/32/64-bit variants) built around autogenerated `mlx5_ifc_*` layouts from `mlx5_ifc.h`.
- Core constants for commands, inline modes, CQ state, memory-key flags, page sizes, blue-flame/UAR sizing, ODP, RoCE, event types, opcodes, flow-table match domains, wake-on-LAN, capability types, and more.
- Hardware/firmware structs: command layout, init segment, health buffer, EQE variants and union, error CQE, `mlx5_cqe64`/`mlx5_cqe128`, SRQ next segment, mkey segment, TLS segments, ODP caps, PTP/PPS/module/temp/page-fault event payloads.
- Capability getter macros (`MLX5_CAP_*`) form a standardized access layer over HCA capability blocks stored in `mdev->caps`.

Dependencies: endian types, `rdma/ib_verbs.h`, autogenerated IFC layout header, bitfield utilities. This is the protocol definition bedrock for the `mlx5` driver stack.

Integration role:
- Serves as the canonical firmware interface description used by command builders/parsers throughout `mlx5`.
- Lets code manipulate packed command structures without hand-coded shifts.
- Centralizes event, CQE, capability, and WQE layout knowledge for both networking and RDMA features.

Risks:
- The macro layer is powerful but unforgiving: wrong `typ`/`fld` pairs become silent mis-encodings of firmware commands.
- Packed structs and endianness conversions are pervasive; mistakes can manifest as device command failures far from the bug site.
- Capability macros assume `mdev->caps` has been allocated/populated for the relevant cap type; callers need initialization discipline.
- This header mixes many generations/features; grep-based discovery can mislead if a capability gate is missed.

Study notes: for `mlx5`, this header is the schema. Understanding the accessor macro family is prerequisite to reading almost any `mlx5` command or event-handling code.

## `sources/bpf-next/include/linux/mlx5/doorbell.h`
Purpose: minimal `mlx5` doorbell MMIO helper.

Important symbols/configuration:
- Doorbell offsets: `MLX5_BF_OFFSET`, `MLX5_CQ_DOORBELL`.
- `mlx5_write64()` performs a raw 64-bit MMIO write on 64-bit, or two 32-bit writes on 32-bit.

Dependencies/integration: used by CQ/WQ posting paths to ring UAR doorbells.

Risks:
- Unlike `mlx4/doorbell.h`, this helper explicitly does no locking on 32-bit; callers must serialize around it themselves.
- The comment notes future desire for relaxed MMIO accessors, so current ordering/performance tradeoffs are deliberate.

Study notes: the contrast with `mlx4` is instructive: same basic hardware need, but `mlx5` pushes locking responsibility entirely to higher layers.
