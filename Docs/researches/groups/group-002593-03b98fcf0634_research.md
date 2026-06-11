## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_mactable.c`

Purpose: hardware MAC/FDB table management for the Sparx5 switch, plus a software shadow list used to reconcile hardware-learned entries with Linux bridge switchdev notifications. It handles direct learn/forget/lookup operations, multicast CPU sync hooks, periodic hardware table scans, and ageing configuration.

Important symbols/configuration:
- `MAC_CMD_*` defines the hardware MAC table command opcodes sent through `LRN_COMMON_ACCESS_CTRL`.
- `MAC_ENTRY_ADDR_TYPE_*` distinguishes unicast port destinations vs multicast index destinations in hardware entries.
- `struct sparx5_mact_entry` is the software shadow entry keyed by `(mac, vid, port)` with flags `MAC_ENT_ALIVE`, `MAC_ENT_MOVED`, `MAC_ENT_LOCK`.
- `sparx5_mact_wait_for_completion()` polls `LRN_COMMON_ACCESS_CTRL_MAC_TABLE_ACCESS_SHOT` with `readx_poll_timeout`; `TABLE_UPDATE_TIMEOUT_US` is 100 ms.
- `sparx5_mact_select()` packs `(vid, mac)` into `LRN_MAC_ACCESS_CFG_0/1`; `sparx5_mact_get()` unpacks them back.
- `sparx5_mact_learn()`, `sparx5_mact_find()`, `sparx5_mact_forget()`, `sparx5_mact_getnext()` are the core hardware accessors under `sparx5->lock`.
- `sparx5_add_mact_entry()` / `sparx5_del_mact_entry()` manage the SW list and emit `SWITCHDEV_FDB_ADD_TO_BRIDGE` / `SWITCHDEV_FDB_DEL_TO_BRIDGE`.
- `sparx5_mact_pull_work()` is the periodic reconciliation worker queued every `SPX5_MACT_PULL_DELAY`.
- `sparx5_set_ageing()` programs `LRN_AUTOAGE_CFG(0)` in 10 ms units.

Dependencies:
- Uses register helpers/macros from `sparx5_main.h` / `sparx5_main_regs.h`: `spx5_rd`, `spx5_wr`, `spx5_rmw`, `LRN_*`.
- Uses switchdev bridge notifier APIs from `<net/switchdev.h>`.
- Consumes `sparx5` state from the header: `lock`, `mact_lock`, `mact_entries`, `bridge_mask`, `ports`, `data->consts`, `mact_queue`.
- Multicast sync entry points integrate with netdev private data via `struct sparx5_port`.

Integration role:
- Bridges Linux FDB semantics to the hardware learning table.
- Keeps a software mirror so periodic pulls do not re-notify already-known entries and can detect disappeared/moved hardware-learned MACs.
- Initializes MAC table state during driver bring-up: flush all entries, set ageing, add broadcast-to-CPU entry, start workqueue scan loop.

Risks:
- `sparx5_del_mact_entry()` holds `mact_lock` while calling `sparx5_mact_forget()`, which takes `sparx5->lock`; any reverse lock order elsewhere would deadlock.
- `devm_kzalloc(..., GFP_ATOMIC)` is used outside obvious atomic context; conservative but may be unnecessarily restrictive.
- The worker scans until `sparx5_mact_get()` fails; error vs end-of-table is not distinguished here.
- `sparx5_add_mact_entry()` suppresses duplicate SW entries by checking hardware first, but races are still possible between hardware learning and worker reconciliation.
- Locked entries are skipped during `getnext()` when `SCAN_NEXT_IGNORE_LOCKED_ENA` is set; study whether this matches all intended callers.

Study notes:
- Follow the lifecycle: `mact_init()` -> bridge add/delete paths -> `mact_pull_work()` reconciliation -> `mact_deinit()`.
- The SW shadow table is not authoritative; hardware is treated as source of truth during periodic pull.
- Address encoding and `ADDR_TYPE` selection are central to understanding unicast vs multicast destination programming.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_main.c`

Purpose: top-level platform driver for Sparx5/LAN969x switch chips. It maps MMIO targets, probes device-tree ports, initializes switch core/clocking/forwarding/subsystems, creates per-port netdev/phylink objects, and tears everything down on remove.

Important symbols/configuration:
- `sparx5_main_iomap[]` is the static target-to-offset/range map used to populate `sparx5->regs[]`; this is the driver’s MMIO layout contract.
- `is_sparx5()` and `sparx5_init_features()` classify target chip IDs and set `SPX5_FEATURE_PSFP` / `SPX5_FEATURE_PTP`.
- `sparx5_create_targets()` maps platform memory resources and derives base pointers for all `enum sparx5_target` blocks.
- `sparx5_create_port()` creates a netdev, seeds `struct sparx5_port`, initializes VLAN defaults, configures `phylink_config.supported_interfaces`, and creates phylink with `sparx5_phylink_mac_ops`.
- `sparx5_init_ram()` performs multi-block RAM initialization by writing `*_RAM_INIT` / reset bits and polling for completion.
- `sparx5_init_switchcore()` resets EACL init, ensures RAM is initialized, resets counters, and enables switch core via `HSCH_RESET_CFG_CORE_ENA`.
- `sparx5_init_coreclock()` selects supported core frequencies per chip type, programs PLL/clock-dependent registers, and updates `sparx5->coreclock`.
- `sparx5_qlim_set()` computes shared queue watermarks from `buf_size`.
- `sparx5_frame_io_init()` prefers FDMA IRQ mode, falls back to manual register-based extraction/injection IRQ mode.
- `sparx5_board_init()` optionally remaps SGPIO signal-detect sources.
- `sparx5_forwarding_init()` sets UPSIDs, enables CPU/internal ports, clears flood PGIDs, enables CPU-copy behaviors, forces FCS update on injected frames, and enables queue watermarks.
- `mchp_sparx5_probe()` is the orchestration path with staged cleanup labels; `mchp_sparx5_remove()` reverses runtime init.

Dependencies:
- Heavily depends on `sparx5_main.h` contracts: `struct sparx5`, `sparx5_ops`, constants, register helpers.
- Ties into many subsystems exposed elsewhere: netdev creation, VLAN/PGID/calendar/QoS/VCAP/MACT/stats/PTP/frame I/O/notifier registration.
- Uses device tree (`of_*`, `devm_of_phy_get`, `of_get_phy_mode`, `microchip,bandwidth`, `microchip,sd-sgpio`) as probe-time configuration source.
- `lan969x/lan969x.h` contributes alternate match data under `CONFIG_LAN969X_SWITCH`.

Integration role:
- Central glue layer connecting hardware description (`sparx5_desc`, `sparx5_regs`, `sparx5_consts`, `sparx5_ops`) to runtime driver state.
- Establishes the initialization ordering of all major subsystems; this file is the best map of runtime dependencies.
- Supports both classic Sparx5 and LAN969x-compatible variants through `device_get_match_data()` and target-specific clock/feature logic.

Risks:
- `sparx5_main_iomap[]` is large and manual; any offset/range mistake corrupts all register access.
- Probe continues past some per-port DT parsing errors using `continue`; malformed ports may silently reduce `idx` vs `port_count`.
- Cleanup ordering is critical; partial failures rely on label correctness rather than per-subsystem refcounting.
- Clock selection logic is chip-specific and partly hardcoded; unsupported combinations return errors, but defaults differ across variants.
- Frame I/O fallback behavior depends on IRQ availability and chip revision checks; failure modes can be hardware-specific.

Study notes:
- Read `mchp_sparx5_probe()` as the subsystem dependency graph.
- `sparx5_create_targets()` explains how register IDs become actual MMIO pointers used everywhere else.
- The `sparx5_ops` table is the main abstraction seam between common code and chip-family-specific implementations.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_main.h`

Purpose: shared driver header defining the Sparx5 core data model, chip/port constants, subsystem interfaces, and the low-level MMIO accessor layer used by the rest of the driver.

Important symbols/configuration:
- Chip identity and capability enums: `enum spx5_target_chiptype`, `enum sparx5_feature`, `enum sparx5_core_clockfreq`.
- Core topology constants: `SPX5_PORTS`, `SPX5_PORTS_ALL`, CPU/VD internal port IDs, PGID IDs, buffer sizes, DMA channel/count limits, PTP counts, scheduling constants.
- Runtime structs:
  - `struct sparx5_port_config` captures DT/runtime link configuration.
  - `struct sparx5_port` is the per-netdev/per-port state holder, including phylink, VLAN defaults, PTP TX queueing, and TC template list.
  - `struct sparx5_rx` / `struct sparx5_tx` describe FDMA receive/transmit state and buffer ownership.
  - `struct sparx5_phc`, `struct sparx5_mdb_entry`, `struct sparx5_mall_entry` model PTP, multicast DB, and flow-action state.
  - `struct sparx5_regs`, `struct sparx5_consts`, `struct sparx5_ops`, `struct sparx5_match_data` are the static hardware description tables.
  - `struct sparx5` is the top-level device state aggregating locks, port pointers, bridge/VLAN bitmaps, workqueues, interrupts, FDMA/PTP/VCAP/PGID state, and match data.
- Register helpers:
  - `spx5_offset()`, `spx5_addr()`, `spx5_inst_addr()` compute register addresses from generated register-model parameters.
  - `spx5_rd()`, `spx5_wr()`, `spx5_rmw()` and `*_inst_*` variants are the basic MMIO primitives used across the driver.
- Utility helpers: `sparx5_clk_period()` encodes core-clock-to-picoseconds mapping; `sparx5_is_baser()` classifies BASE-R PHY modes.

Dependencies:
- Pulls in Linux netdev, PHY/phylink, VLAN, bitmap, PTP, hrtimer, debugfs, flow offload, and FDMA API headers.
- Includes `sparx5_main_regs.h`, which must define `enum sparx5_target` values and the many register-field macros consumed by the inline accessors.
- Declares cross-file APIs for MAC table, VLAN, calendar, stats, PTP, VCAP, PGID, mirror, QoS, FDMA, packet paths, and netdev operations.

Integration role:
- Establishes the ABI within this driver directory: other `.c` files share state through `struct sparx5` / `struct sparx5_port` and call each other through the prototypes here.
- Encodes the hardware description tables and ops indirection that let a single driver support multiple chip variants.
- The accessor macros/functions are the foundation for all register-model-based code generation and MMIO access.

Risks:
- `struct sparx5` is very large and cross-cutting; lock ordering and lifetime rules are implicit rather than encoded.
- Hardware register accessors rely on caller-supplied dimensions/indices; misuse can still compile and only trigger `WARN_ON`.
- Many constants are hardware-contract values; incorrect edits would have broad behavioral impact.
- Function-pointer table `struct sparx5_ops` is only partially populated per platform in visible code; callers must know which hooks are mandatory.

Study notes:
- Start with `struct sparx5` and `struct sparx5_port`; they explain almost every subsystem touchpoint.
- The inline accessors are worth understanding early because most register macros expand into their parameter lists.
- This header doubles as a driver subsystem index: the prototype blocks show which source files own which responsibilities.
