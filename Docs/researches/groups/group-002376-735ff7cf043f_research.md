## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_dynamic_config.c`
Purpose: implements the runtime SPI “dynamic configuration” path for SJA1105/SJA1110 switch tables, avoiding full switch resets for supported blocks. It defines per-family packing rules, dispatch tables (`sja1105et_dyn_ops`, `sja1105pqrs_dyn_ops`, `sja1110_dyn_ops`), generic read/write APIs, and the E/T FDB hash helper.

Important symbols/configuration: `struct sja1105_dyn_cmd` models command bits; `enum sja1105_hostcmd` adapts newer HOSTCMD semantics; many `*_cmd_packing` / `*_entry_packing` functions encode family-specific register layouts and command/entry overlap hacks; access flags `OP_READ/WRITE/DEL/SEARCH/VALID_ANYWAY` define per-table capabilities; `SJA1105_MAX_DYN_CMD_SIZE` bounds stack buffers; `sja1105_dynamic_config_read` and `_write` are the public runtime entry points.

Dependencies: relies on `sja1105_packing`/`sja1105_pack`, SPI helpers `sja1105_xfer_buf`, `read_poll_timeout`, table packing helpers from static-config code, `priv->info->dyn_ops`, and `priv->dynamic_config_lock`. Several entry packers reuse types and constants from `sja1105.h`.

Integration role: this is the core abstraction used by higher-level features in `sja1105_main.c`, PTP management route TX, FDB maintenance, VLAN/MAC updates, CBS, mirroring, and some SJA1110 read-only status/config blocks.

Risks: hardware quirks are encoded as explicit hacks, especially L2 lookup, VLAN lookup, management route, and SJA1110 TYPE_ENTRY/VALIDENT translation; wrong bit offsets or wrong `packed_size` would corrupt unrelated registers. `sja1105_dynamic_config_poll_valid` treats missing `VALIDENT` as acceptable only for `OP_VALID_ANYWAY` tables, so incorrect access flags can turn successful reads into `-ENOENT`. `SJA1105_MAX_DYN_CMD_SIZE` assumes the largest dynamic payload is `SJA1110_SIZE_GENERAL_PARAMS_DYN_CMD`.

Study notes: the large comment block at top is the architectural key. The dyn ops arrays are the quickest map of what each chip family supports dynamically. `sja1105et_fdb_hash` explains first-generation FDB binning and is consumed by E/T FDB add/delete logic in `sja1105_main.c`.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_dynamic_config.h`
Purpose: declares the dynamic-config interface types shared across the driver.

Important symbols/configuration: `SJA1105_SEARCH` is the sentinel index for search-based reads; `struct sja1105_dynamic_table_ops` defines the per-table contract (`entry_packing`, `cmd_packing`, `max_entry_count`, `packed_size`, `addr`, `access`); `struct sja1105_mgmt_entry` is the unpacked management-route payload shape; extern declarations expose the three family-specific ops tables.

Dependencies: includes `sja1105.h` and `linux/packing.h`; function pointers depend on the opaque `struct sja1105_dyn_cmd` defined in the `.c` file.

Integration role: this header is the shared ABI between dynamic-config implementation and callers such as the main driver, FDB/VLAN code, and management-route transmit code.

Risks: the header intentionally hides `struct sja1105_dyn_cmd`, so packer callbacks are only usable through the declared interface. `sja1105_mgmt_entry` shape must stay aligned with the packing implementations in `sja1105_dynamic_config.c`.

Study notes: treat `struct sja1105_dynamic_table_ops` as the central descriptor for all runtime-reconfigurable blocks.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_ethtool.c`
Purpose: exposes per-port hardware counters through ethtool stats APIs.

Important symbols/configuration: `enum sja1105_counter_index` enumerates all counters, split between common E/T counters and extra P/Q/R/S ETHER counters; `struct sja1105_port_counter` stores area, name, register offset, bit range, and 64-bit-ness; `sja1105_port_counters[]` is the static register map; public hooks are `sja1105_get_ethtool_stats`, `sja1105_get_strings`, and `sja1105_get_sset_count`.

Dependencies: uses `priv->info->regs->stats[...]` register bases from chip info, `sja1105_xfer_buf` for SPI reads, `sja1105_unpack` for field extraction, and DSA/ethtool helpers.

Integration role: wired into `dsa_switch_ops` in `sja1105_main.c` to provide userspace visibility into MAC, HL1/HL2, and ETHER diagnostics.

Risks: the counter table is the ABI here; wrong offsets or bit ranges silently misreport stats. Device-family branching is coarse (`E/T` vs “others”), so the enum/table ordering must preserve the `__MAX_*` split. Failed reads stop population mid-stream and log once.

Study notes: `is_64bit` controls 8-byte SPI reads; otherwise fields are extracted from 4-byte registers. The name array being empty is used as a skip marker.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_flower.c`
Purpose: implements tc flower offload for this switch family, covering port/TC policers, broadcast policers, VL redirect/drop/trap rules, and gate actions.

Important symbols/configuration: `sja1105_rule_find` locates per-cookie rules in `priv->flow_block.rules`; `sja1105_find_free_l2_policer` allocates from `l2_policer_used`; `sja1105_setup_bcast_policer` and `_tc_policer` rewrite the static L2 policing table then call `sja1105_static_config_reload`; `sja1105_flower_parse_key` accepts only a small subset of dissector keys and maps them into `struct sja1105_key`; `sja1105_cls_flower_add/del/stats` are the DSA-facing entry points.

Dependencies: relies on flow dissector/action APIs, netlink extack reporting, the static config table `BLK_IDX_L2_POLICING`, VL helper functions from `sja1105_vl.h`, and DSA topology helpers for trap/redirect destinations.

Integration role: this is the policy layer for switchdev flower offload. It shares state with main-driver reset-sensitive configuration through `static_config_reload` and uses `flow_block.rules` for lifecycle tracking.

Risks: offload support is intentionally narrow; unsupported masks or action combinations fail early. Rule creation mutates shared policer indirection entries across all attached ports in a rule’s `port_mask`, so cookie reuse semantics matter. Reload-based programming means these operations are more disruptive than dynamic-config-only updates.

Study notes: the key parser is the best summary of what hardware matching is actually exposed here. `FLOW_ACTION_GATE` requires a paired redirect/trap path before scheduling reload.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_main.c`
Purpose: main DSA driver body for probe/setup/teardown and most runtime switch behavior: static table initialization, bridge/VLAN/FDB handling, dynamic MAC/VLAN/FDB updates, policing, CBS, mirroring, management-route TX, phylink integration, and reset/reload orchestration.

Important symbols/configuration: `sja1105_static_config_load` rebuilds all static tables via helpers such as `sja1105_init_mac_settings`, `_mii_settings`, `_static_fdb`, `_static_vlan`, `_l2_lookup_params`, `_l2_forwarding`, `_l2_policing`, `_general_params`, `_avb_params`; `sja1105_static_config_reload` preserves runtime state across reset and re-syncs PTP/TAS/CBS; FDB ops split by generation (`sja1105et_fdb_add/del`, `sja1105pqrs_fdb_add/del`); bridge/VLAN methods update static tables plus dynamic tables; `sja1105_switch_ops` is the driver’s exported DSA vtable; probe validates chip ID against DT and registers PTP/MDIO/devlink/tag_8021q.

Dependencies: depends heavily on all companion units: SPI transport, dynamic config, PTP, MDIO, TAS, flower, VL helpers, DSA/phylink/of APIs, and chip description in `priv->info`. Runtime synchronization uses `fdb_lock`, `mgmt_lock`, `dynamic_config_lock`, and `ptp_data.lock`.

Integration role: this is the coordinator. It converts Linux DSA/switchdev/phylink requests into either dynamic reconfiguration writes or full static-config rebuild/reload cycles, while keeping software shadow tables authoritative.

Risks: many features require static reloads, so any caller touching those paths implicitly resets the switch. The driver keeps software mirrors of mutable hardware state (`static_config.tables`, MAC speed overrides, flood bitmaps, policer/CBS state), so divergence between shadow state and hardware is a core failure mode. Several operations ignore return values in void callbacks (`sja1105_bridge_stp_state_set`, mirror delete path), so failures may only surface indirectly.

Study notes: read this file as the feature map. The static table init helpers show intended default topology and policy. `sja1105_static_config_reload` is especially important because it explains why the driver backs up runtime state and how it preserves PHC continuity across resets.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_mdio.c`
Purpose: exposes internal MDIO-accessible blocks over software-created `mii_bus` instances: PCS/XPCS access and SJA1110 internal BASE-TX / BASE-T1 MDIO buses.

Important symbols/configuration: `sja1105_pcs_mdio_read_c45` / `_write_c45` handle SJA1105R/S XPCS access via direct SPI-mapped vendor MMDs; `sja1110_pcs_mdio_read_c45` / `_write_c45` add a banked addressing scheme using `SJA1110_PCS_BANK_REG`; `sja1105_base_t1_encode_addr` and related C22/C45 helpers implement the encoded MDIO-over-SPI command format for internal 100BASE-T1 PHYs; `sja1105_mdiobus_*_register/unregister` manage bus creation; `sja1105_mdiobus_register` is the public coordinator.

Dependencies: uses Linux MDIO/PCS/XPCS frameworks, OF child discovery for `"mdios"` and compatible internal-bus nodes, `priv->info->regs` for base addresses, and SPI helpers `sja1105_xfer_u32`.

Integration role: lets phylink/XPCS logic and internal PHY access work through standard MDIO abstractions even though underlying transport is SPI. `sja1105_main.c` calls register/unregister during setup/teardown.

Risks: address translation is chip-specific and easy to break, especially SJA1110 bank/offset math and the reserved `0xff` offset. PCS presence is gated by `regs->pcs_base[phy] != SJA1105_RSV_ADDR`; wrong tables in `sja1105_info` would expose nonexistent hardware. Some PCS reads return synthetic PHY IDs for probing compatibility.

Study notes: there are three distinct MDIO backends here: SJA1105 PCS, SJA1110 PCS, and SJA1110 internal PHY buses. The creation path is layered so PCS can exist even without DT-declared internal MDIO child buses.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_ptp.c`
Purpose: implements hardware timestamping and PHC support: RX/TX timestamp delivery, PTP clock read/set/step/frequency adjustment, external timestamp polling, and PTP_CLK pin perout/extts control.

Important symbols/configuration: `SJA1105_MAX_ADJ_PPB`, `SJA1105_CC_MULT_*` define the frequency-adjust scaling; `sja1105et_ptp_cmd_packing` and `sja1105pqrs_ptp_cmd_packing` encode PTP control registers; `sja1105_ptp_commit` sends/reads control words; `sja1105_tstamp_reconstruct` rebuilds full timestamps from partial MAC timestamps on older chips; `sja1105_ptpegr_ts_poll` polls egress timestamp registers; `__sja1105_ptp_gettimex`, `__sja1105_ptp_settime`, `__sja1105_ptp_adjtime` are the core locked helpers; `sja1105_ptp_clock_register` populates `ptp_clock_info` and initializes queues/timer.

Dependencies: uses SPI register helpers, Linux PTP core, DSA skb timestamp hooks, TAS synchronization hooks (`sja1105_tas_clockstep`, `sja1105_tas_adjfreq`), and per-chip behavior from `priv->info` (`ptp_ts_bits`, `ptpegr_ts_bytes`, RX/TX timestamp callbacks).

Integration role: supplies DSA `get_ts_info`, `port_{rx,tx}tstamp`, and hwtstamp get/set hooks via `sja1105_main.c`, and cooperates with management-route TX and SJA1110 meta timestamp handling.

Risks: older chips expose only partial MAC timestamps, so reconstruction must happen within one wrap window. EXTS polling is lossy by design because hardware has no FIFO and the code polls at a low fixed cadence. PTP clock mode must be switched correctly between set/add before writing `PTPCLKVAL`. There are separate timestamp paths for SJA1105 and SJA1110, increasing behavioral split.

Study notes: distinguish synchronous TX timestamping on SJA1105 (`sja1105_ptp_txtstamp_skb`) from SJA1110’s meta-frame-based asynchronous completion (`sja1110_process_meta_tstamp`). The comments around EXTS and partial timestamp reconstruction are especially informative.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_ptp.h`
Purpose: shared PTP declarations plus the non-PTP stub layer when `CONFIG_NET_DSA_SJA1105_PTP` is disabled.

Important symbols/configuration: `SJA1105_TICK_NS` fixes hardware tick size at 8 ns; inline converters `ns_to_sja1105_ticks`, `sja1105_ticks_to_ns`, `future_base_time`, `ns_to_sja1105_delta`, `sja1105_delta_to_ns` are small ABI helpers used by PTP/TAS logic; `struct sja1105_ptp_cmd` and `struct sja1105_ptp_data` define the control/state layout when PTP is enabled.

Dependencies: includes `<linux/timer.h>` and assumes DSA/PTP types from transitive includes in `sja1105.h`.

Integration role: gives the rest of the driver a uniform call surface regardless of whether PTP support is built in; the `#else` branch preserves buildability by replacing functions with stubs or `NULL` hooks.

Risks: the disabled-config path intentionally changes several function-like interfaces into `NULL` macros, so call sites must only use them where nullable hooks are valid. The stub `struct sja1105_ptp_data` keeps only a mutex to satisfy users in `sja1105_main.c`.

Study notes: this header is small but important for understanding compile-time feature shaping and the shared tick/delta math.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_spi.c`
Purpose: provides the SPI transport layer, static configuration upload/reset logic, register maps, and per-chip `sja1105_info` descriptors tying the whole driver together.

Important symbols/configuration: `sja1105_xfer` chunks SPI payloads according to controller limits, packs message headers via `sja1105_spi_message_pack`, and optionally requests software PTP timestamps on transfers; `sja1105_xfer_buf`, `_u64`, `_u32` are typed helpers used everywhere else; `sja1105et_reset_cmd`, `sja1105pqrs_reset_cmd`, `sja1110_reset_cmd` issue family-specific resets; `sja1105_inhibit_tx` gates egress before resets; `static_config_buf_prepare_for_upload` validates and packs the static config plus final CRC; `sja1105_static_config_upload` performs reset/upload/status retry loops; `sja1105*_regs` tables define raw addresses; `sja1105*_info` structures define capabilities, callbacks, and register maps per chip variant.

Dependencies: depends on Linux SPI core, packing helpers, static-config packing/validation/CRC routines, many callbacks defined in other files (clocking, PTP packers, FDB ops, dynamic ops, MDIO ops, timestamp handlers).

Integration role: this file is the hardware abstraction foundation. Almost every other source file reaches hardware through these helpers, and `sja1105_info` is the dispatch object consumed by probe/setup/runtime code.

Risks: SPI chunking and header packing are fundamental correctness points; any mistake corrupts all device access. Static upload retry logic checks only selected status bits, so status-map correctness is critical. `sja1105_info` tables are large cross-file integration objects; wrong callback/register/capability assignments would misconfigure whole chip families.

Study notes: the most important reading order is `sja1105_xfer*` -> `sja1105_static_config_upload` -> `sja1105*_info`. The info tables are effectively the per-SoC ABI manifest for this driver subset.
