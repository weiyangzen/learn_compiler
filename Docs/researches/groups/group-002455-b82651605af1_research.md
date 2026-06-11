## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman.c`
Core FMan platform driver and hardware bring-up for Freescale/NXP DPAA Frame Manager. It owns SoC discovery from DT, MMIO register block layout, MURAM-backed resource allocation, exception/IRQ dispatch, per-port resource accounting, and exported control/query APIs for MAC/port subdrivers.

Important symbols/configuration:
- Large register/bitfield map for DMA, FPM, BMI, QMI, HWP, IRAM, interrupt enables, and default thresholds.
- Runtime state is split between `struct fman_state_struct` (detected SoC limits, accumulated allocations, exception bitmap, QMan channel info) and `struct fman_cfg` (pre-init configuration staged until `fman_init()` completes).
- Register overlay structs: `fman_fpm_regs`, `fman_bmi_regs`, `fman_qmi_regs`, `fman_dma_regs`, `fman_hwp_regs`, `fman_iram_regs`.
- Exported APIs used by other FMan pieces: `fman_register_intr()`, `fman_set_port_params()`, `fman_reset_mac()`, `fman_set_mac_max_frame()`, `fman_get_revision()`, `fman_get_qman_channel_id()`, `fman_get_max_frm()`, `fman_get_rx_extra_headroom()`, `fman_bind()`.

Dependencies/integration:
- Depends on `fman_muram` for internal RAM allocation and `fman_keygen` for KeyGen init.
- MAC drivers register normal/error callbacks through `fman_register_intr`; `fman_irq()` and `fman_err_irq()` fan-in FMan and MAC interrupts.
- DT parsing in `read_dts_node()` supplies base address, IRQs, clock, QMan channel range, and MURAM resource; `fman_probe()` sequences `fman_config()` then `fman_init()`.

Risks / code notes:
- `is_init_done()` is intentionally inverted: it returns `true` when `cfg == NULL`, meaning initialization is already finished. The name is easy to misuse.
- `fman_init()` clears `state->exceptions` with enum values `FMAN_EX_*` instead of exception bitmasks `EX_*` in two places; that looks like a real bitmask bug.
- `free_init_resources()` frees FIFO memory using `fman->fifo_size`, but `fifo_size` is never set in this file after allocation; cleanup looks incomplete for FIFO.
- `fman_muram_init()`, `keygen_init()`, and allocated state/config have no visible remove-path teardown because the platform driver has no `.remove`.
- Error/erratum handling is SoC-revision-specific and very stateful (`fill_soc_specific_params()`, `fman_reset()`), so revision mismatches are high-risk.

Study notes:
- Read in order: `fman_config()` -> `fill_soc_specific_params()` -> `fman_init()` -> `dma_init()/fpm_init()/bmi_init()/qmi_init()` -> IRQ handlers.
- Port resource accounting lives in `set_size_of_fifo()`, `set_num_of_tasks()`, and `set_num_of_open_dmas()`; those are the key admission-control points for port drivers.
- Boot/module params only cover RX headroom and global max frame length; most hardware tuning is hard-coded or revision-derived.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman.h`
Public FMan core header exposing frame descriptor status bits, common enums/structs, DT/runtime object layout, and the API surface used by MAC and port drivers.

Important symbols/configuration:
- FD command/error/status macros (`FM_FD_CMD_*`, `FM_FD_ERR_*`) describe ABI-visible frame metadata.
- Core enums: `fman_port_type`, `fman_exceptions`, `fman_event_modules`, `fman_intr_type`, `fman_inter_module_event`.
- Shared structs: `fman_rev_info`, `fman_prs_result`, `fman_buffer_prefix_content`, buffer pool descriptors, `fman_dts_params`, `fman_port_init_params`, and the central `struct fman`.
- Callback typedefs: `fman_exceptions_cb`, `fman_bus_error_cb`.

Dependencies/integration:
- Included by MAC-specific drivers and any code configuring ports or consuming FMan services.
- `struct fman` embeds register pointers, interrupt callback slots, MURAM/KeyGen handles, LIODN bookkeeping, and DT-derived resources.

Risks / study notes:
- This header exposes a large mutable internal object (`struct fman`) rather than a strict opaque handle, so callers are tightly coupled to driver internals.
- Many function contracts depend on init state but that state machine is not encoded in types; callers must respect comments and sequencing from `fman.c`.
- Useful map when studying other files: this header tells you which fields are owned by FMan core versus per-MAC drivers.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_dtsec.c`
dTSEC MAC implementation for older 1G FMan MAC blocks. It programs dTSEC registers, wires the MAC into phylink/PCS, manages multicast/unicast filtering, and registers its interrupt handlers through the FMan interrupt multiplexer.

Important symbols/configuration:
- `struct dtsec_regs` is the full dTSEC MMIO layout, including MAC config, hash tables, and MIB counters.
- `struct dtsec_cfg` holds software defaults such as pause timing, IPG, preamble length, prepend bytes, and maximum frame size.
- `struct fman_mac` here is the dTSEC-private MAC object, carrying register pointer, callbacks, hashes, TBI PCS device, phylink PCS, and FMan revision.
- Main setup path: `dtsec_initialization()` -> `dtsec_config()` -> `dtsec_init()` -> `init()`.

Dependencies/integration:
- Uses FMan exports for revision lookup, interrupt registration, MAC reset, and max-frame coordination.
- Hooks into phylink via `dtsec_mac_ops` and a clause-22 PCS wrapper (`dtsec_pcs_ops`) over the TBI MDIO device.
- Uses shared hash-table helpers from `fman_mac.h`.

Risks / code notes:
- `dtsec_isr()` contains a documented TX lockup erratum workaround with `FIXME: This races with the rest of the driver!`; that path manipulates RX/TX stop and MAC reset inside interrupt context.
- `dtsec_enable()` and `dtsec_disable()` are stubs, so “enable/disable” lifecycle is mostly link-state driven rather than resource driven.
- `event_cb` is validated in `check_init_parameters()` but this file primarily routes to `exception_cb`; the event path is thin.
- Hash programming depends on `RCTRL_GHTX` state and CRC bucket computation; multicast/unicast behavior differs subtly.

Study notes:
- The phylink-facing behavior is concentrated in `dtsec_select_pcs()`, `dtsec_mac_config()`, `dtsec_link_up()`, and `dtsec_link_down()`.
- Filtering logic is split between exact station address programming (`set_mac_address()`) and hash-table bucket management (`dtsec_add_hash_mac_address()` / `dtsec_del_hash_mac_address()`).
- Initialization also configures the TBI PHY through `mdiodev_write()` to reset and clock-select the internal PCS.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_dtsec.h`
Thin declaration header for dTSEC initialization.

Important symbols/configuration:
- Declares `dtsec_initialization(struct mac_device *mac_dev, struct device_node *mac_node, struct fman_mac_params *params)`.

Dependencies/integration:
- Bridges generic MAC discovery code to the concrete dTSEC implementation.
- Pulls in `fman_mac.h`, so callers get the shared MAC abstraction types.

Study notes:
- No policy here; all meaningful behavior lives in `fman_dtsec.c`.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_keygen.c`
Hard-coded KeyGen/receive-hashing driver for FMan. It initializes the KeyGen block, manages scheme slots, programs indirect scheme registers, binds schemes to hardware ports, and exposes a small API for per-port hashing setup.

Important symbols/configuration:
- MMIO layouts: `struct fman_kg_regs`, `struct fman_kg_scheme_regs`, `struct fman_kg_pe_regs`.
- Driver state: `struct keygen_scheme` and `struct fman_keygen`.
- Public APIs: `keygen_init()` and `keygen_port_hashing_init()`.
- Hard-coded hashing behavior:
  - symmetric hashing default disabled,
  - fixed extraction fields in `DEFAULT_HASH_KEY_EXTRACT_FIELDS`,
  - default IPv4/L4 fallback values in `DEFAULT_HASH_KEY_IPv4_ADDR` and `DEFAULT_HASH_KEY_L4_PORT`.

Dependencies/integration:
- `fman_init()` in `fman.c` calls `keygen_init(fman->kg_regs)`.
- Port-level hashing consumers are expected to call `keygen_port_hashing_init()` with HW port ID and FQID spread parameters.

Risks / code notes:
- `keygen_write_ar_wait()` busy-spins until GO clears and has no timeout, so a wedged KeyGen block can hang the caller indefinitely.
- `keygen_init()` clears all 64 port bindings and classification plans but ignores return values from `keygen_write_ar_wait()`.
- `keygen_port_hashing_init()` validates `hash_size` as power-of-two but does not enforce the comment requirement that `base_fqid` be aligned to `hash_size`.
- No locking is visible around scheme allocation or binding; concurrent callers could race scheme selection and programming.
- Only initialization and additive port hashing are visible; there is no teardown/unbind API in this subset.

Study notes:
- The critical programming flow is `keygen_port_hashing_init()` -> `keygen_scheme_setup()` -> `keygen_write_scheme()` -> `keygen_bind_port_to_schemes()`.
- The scheme model is intentionally limited: one scheme per port, hard-coded indirect enqueue behavior, no shared/multi-tenant scheme logic.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_keygen.h`
Minimal public KeyGen API header.

Important symbols/configuration:
- Opaque forward declarations for `struct fman_keygen` and `struct fman_kg_regs`.
- Declares `keygen_init()` and `keygen_port_hashing_init()`.

Dependencies/integration:
- Consumed by `fman.c` and any code enabling FMan Rx hashing.

Study notes:
- The API is intentionally narrow: initialize the block, then attach a hashing scheme to a port. No query or destroy entry points are exposed here.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_mac.h`
Shared MAC-layer definitions and helpers used by both dTSEC and mEMAC drivers. It defines exception enums, MAC init parameters, Ethernet address helpers, pause defaults, and the software hash-table utility used for multicast/unicast filtering bookkeeping.

Important symbols/configuration:
- Address conversion macros: `ENET_ADDR_TO_UINT64`, `MAKE_ENET_ADDR_FROM_UINT64`.
- Common exception enum `fman_mac_exceptions` covering both 1G and 10G-style MACs.
- `struct fman_mac_params` carries MAC ID, parent FMan handle, and exception/event callbacks.
- Hash-table support: `struct eth_hash_entry`, `struct eth_hash_t`, `alloc_hash_table()`, `free_hash_table()`.

Dependencies/integration:
- Included by `fman_dtsec.*` and `fman_memac.*`; those files embed their own private `struct fman_mac` with this header’s shared types.
- Depends on `fman.h` for the parent FMan API and state definitions.

Risks / code notes:
- `ETH_HASH_ENTRY_OBJ(ptr)` uses `hlist_entry_safe()` even though `node` is a `struct list_head`; it may work as a container-of helper, but the choice is odd and worth verifying carefully.
- Hash helpers provide no locking; callers must serialize list updates themselves.
- `DEFAULT_RESET_ON_INIT` is false here, but concrete drivers can override behavior in their own config staging.

Study notes:
- This header is the common vocabulary between generic MAC plumbing and concrete MAC backends.
- The hash-table helpers are software mirrors of hardware filters; hardware programming happens in the concrete drivers, not here.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_memac.c`
mEMAC driver covering newer 1G/2.5G/10G MAC hardware. It handles register programming, phylink/PCS/SerDes integration, multicast filtering, pause/stats support, and interrupt registration through the FMan core.

Important symbols/configuration:
- `struct memac_regs` maps the full mEMAC register set, including statistics counters and interface-mode control.
- `struct memac_cfg` stages reset/pause/promiscuous/max-frame/IPG defaults.
- Private `struct fman_mac` holds PCS handles (`sgmii_pcs`, `qsgmii_pcs`, `xfi_pcs`), optional SerDes PHY, hashes, FMan revision, and feature flags like `allmulti_enabled`.
- Main flow: `memac_initialization()` -> `memac_config()` -> `memac_init()`.

Dependencies/integration:
- Uses FMan services for revision lookup, interrupt registration, and max-frame coordination.
- Integrates with phylink using `memac_mac_ops`; PCS objects are created with `lynx_pcs_create_fwnode()`.
- Uses generic PHY APIs for optional SerDes handling and exposes ethtool stats via helper callbacks.

Risks / code notes:
- `memac_enable()` and `memac_disable()` call PHY lifecycle helpers on `memac->serdes` unconditionally, but `serdes` is explicitly optional during initialization; null handling depends on external guarantees and is worth checking.
- `memac_set_allmulti(false)` clears the whole hardware hash table but does not visibly restore per-address multicast buckets from the retained software lists.
- Interface support is partly inferred from DT and optional SerDes validation; the supported-interface matrix is subtle and split across `memac_supports()`, PCS discovery, and machine-compatible quirks.
- Several SoC/errata special cases are embedded directly in init/link-up logic, especially CRC forwarding and half-duplex capability limits.

Study notes:
- Read phylink flow in `memac_select_pcs()`, `memac_prepare()`, `memac_mac_config()`, `memac_link_up()`, `memac_link_down()`.
- Filtering behavior differs from dTSEC: multicast hash only, no unicast hash support.
- Stats helpers (`memac_get_pause_stats()`, `memac_get_rmon_stats()`, `memac_get_eth_ctrl_stats()`, `memac_get_eth_mac_stats()`) show how the driver expects ethtool consumers to read 64-bit split counters safely.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_memac.h`
Thin declaration header for mEMAC initialization.

Important symbols/configuration:
- Declares `memac_initialization(struct mac_device *mac_dev, struct device_node *mac_node, struct fman_mac_params *params)`.

Dependencies/integration:
- Shared entry point used by MAC discovery/probing code to instantiate the mEMAC backend.

Study notes:
- All implementation detail lives in `fman_memac.c`; this header is just the type bridge.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_muram.c`
Internal memory allocator for FMan MURAM. It wraps a `gen_pool` over an ioremap’d MURAM region and provides offset-based allocation/free helpers used by FMan DMA CAM and FIFO setup.

Important symbols/configuration:
- `struct muram_info` stores `gen_pool`, virtual base, and physical base.
- Public entry points: `fman_muram_init()`, `fman_muram_offset_to_vbase()`, `fman_muram_alloc()`, `fman_muram_free_mem()`.
- Pool granularity is `ilog2(64)`, so allocations are managed at 64-byte units.

Dependencies/integration:
- `fman.c` uses this allocator for DMA CAM and BMI FIFO memory.
- Uses kernel `genalloc` plus `ioremap()`/`memset_io()` for mapped SRAM-like memory.

Risks / code notes:
- There is no visible destroy/deinit API to undo `ioremap()` or destroy the pool.
- `fman_muram_alloc()` returns an `unsigned long` offset but uses `-ENOMEM` as an error sentinel; callers must use `IS_ERR_VALUE()` rather than NULL checks.
- Whole-region zeroing happens in `fman_muram_init()` and each allocation is also zeroed, so consumers rely on zero-initialized MURAM state.

Study notes:
- The allocator works in offsets relative to `muram->vbase`, because hardware registers want offsets while software sometimes needs a directly mapped virtual address.

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_muram.h`
Public MURAM allocator header.

Important symbols/configuration:
- Opaque `struct muram_info`.
- Declares init, alloc, free, and offset-to-vbase conversion helpers.
- Defines `FM_MURAM_INVALID_ALLOCATION` as `-1`.

Dependencies/integration:
- Consumed by FMan core and any code needing to convert between hardware offsets and CPU virtual addresses.

Study notes:
- This API intentionally exposes offsets instead of raw pointers as the primary allocation handle, matching how FMan hardware registers reference MURAM.
