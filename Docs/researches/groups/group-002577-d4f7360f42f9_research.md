## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core.c`
- Purpose: central mlxsw switch-core implementation. It owns device bring-up/teardown, devlink integration, port objects, trap/listener plumbing, register access, firmware flashing, health reporting, and shared workqueues.
- Important symbols: `struct mlxsw_core` is the main state carrier; `struct mlxsw_core_port` wraps `devlink_port`; `struct mlxsw_reg_trans` models async EMAD transactions; `mlxsw_core_bus_device_register()` / `_unregister()` implement the full init/unwind sequence; `mlxsw_reg_query()` / `mlxsw_reg_write()` choose between command interface and EMAD.
- EMAD path: the file defines EMAD Ethernet/TLV layout with `MLXSW_ITEM*` accessors, builds requests in `mlxsw_emad_construct()`, tracks transactions by TID in `mlxsw_core->emad.trans_list`, retries on timeout / busy / receipt-ack, and copies error string TLVs into `trans->emad_err_string` for tracing.
- Devlink integration: `mlxsw_devlink_ops` exposes reload, shared-buffer, trap, flash-update, and info callbacks. Port occupancy is exported as a devlink resource, firmware load policy is a driverinit devlink param, and fatal FW events are surfaced through a health reporter.
- Dependencies visible here: Linux networking/devlink/workqueue/RCU APIs; mlxsw register and command helpers from `reg.h` / `cmd.h`; firmware flashing via `mlxfw`; subcomponents such as linecards, hwmon, thermal, traps, and environment handling.
- Integration role: this is the glue layer between a bus implementation (`struct mlxsw_bus`), a chip-family driver (`struct mlxsw_driver`), and higher-level kernel control planes (`devlink`, netdev, ethtool-adjacent subsystems).
- Risks: cleanup ordering is intricate and reload-aware; listener and EMAD transaction lists mix RCU, spinlocks, mutexes, and workqueues; EMAD TLV parsing reuses `skb->cb`, so layout assumptions are tight; LAG mapping indexing depends on queried resources being valid and correctly sized.
- Study notes: follow `__mlxsw_core_bus_device_register()` top-to-bottom and its error labels; then compare `mlxsw_core_reg_access_cmd()` versus `mlxsw_core_reg_access_emad()`; finally trace trap registration and RX dispatch through `mlxsw_core_skb_receive()`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core.h`
- Purpose: public core header defining mlxsw’s main contracts for bus backends, chip drivers, register access, traps/listeners, port objects, resources, config profiles, and linecard/environment helpers.
- Important symbols: `struct mlxsw_driver` is the chip-family vtable; `struct mlxsw_bus` is the transport/backend vtable; `struct mlxsw_config_profile` describes requested resource/profile knobs; `struct mlxsw_listener` and helper macros (`MLXSW_RXL`, `MLXSW_EVENTL`, `MLXSW_CORE_EVENTL`) define trap/event registrations.
- Configuration surface: bus feature flags `MLXSW_BUS_F_TXRX` and `MLXSW_BUS_F_RESET` gate major behavior; `MLXSW_CORE_RES_VALID/GET` wrap queried resource access; `mlxsw_skb_cb()` overlays driver metadata on `skb->cb`.
- Dependencies visible here: kernel device/netdev/devlink/workqueue types, mlxsw register/command/resource definitions, and `mlxfw` firmware flashing hooks.
- Integration role: every other mlxsw source file uses this header to talk to the core; it is effectively the internal ABI between the common core and per-ASIC/per-bus implementations.
- Risks: many driver callbacks are optional, so callers must tolerate `-EOPNOTSUPP`; `struct mlxsw_skb_cb` must stay within `skb->cb`; config-profile fields are numerous and partly “used_*”-guarded, so mismatched interpretation can silently change hardware programming.
- Study notes: start with `struct mlxsw_driver` and `struct mlxsw_bus`, then the listener macros, then the resource/profile helpers; that gives the quickest map of who calls whom.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_actions.c`
- Purpose: builds and manages flexible ACL action chains (“AFA” blocks), including encoding action records, splitting them into hardware-sized sets, deduplicating shared sets, and holding auxiliary resources like counters, mirrors, policers, samplers, and cookies.
- Important symbols: `struct mlxsw_afa` owns hash tables and global resource caches; `struct mlxsw_afa_block` is one rule’s action chain; `struct mlxsw_afa_set` is one encoded hardware set; `mlxsw_afa_block_commit()` finalizes the chain and links sets by KVDL pointer.
- Resource/caching model: sets are deduplicated by full encoded bytes plus `is_first`; forwarding entries are cached per `local_port`; cookies are cached in an rhashtable and indexed through an `idr`; policers are cached by `fa_index`; block-owned resources are tracked through `struct mlxsw_afa_resource` destructors.
- Encoded actions visible here: VLAN modify, trap/drop/trap-with-cookie, mirror, QoS DSCP/ECN/priority, forwarding, counter, policer, FID set, ignore, multicast router, IP rewrite, L4 port rewrite, and sampler.
- Hardware constraints handled here: `mlxsw_afa_block_need_split()` forces trap and police actions into different sets; set tails are either “goto next binding” or “next set pointer”; `dummy_first_set` is supported through `mlxsw_afa_ops`.
- Dependencies visible here: `item.h` bitfield helpers, trap IDs from `trap.h`, flow offload cookies, `rhashtable`, `idr`, `refcount_t`, and caller-provided hardware ops in `struct mlxsw_afa_ops`.
- Integration role: higher ACL code can describe policy actions declaratively via append helpers, while this file handles hardware packing, KVDL sharing, and cleanup semantics.
- Risks: lifetime management is dense and heavily refcounted; `mlxsw_afa_cookie_hash()` hashes `cookie_len / sizeof(u32)` words, so callers need cookie data shaped for that interface; policer sharing is keyed only by `fa_index`, so the caller must make that key uniquely represent the intended policer parameters.
- Study notes: read the lifecycle in order: `mlxsw_afa_create()` -> `mlxsw_afa_block_create()` -> append helpers -> `mlxsw_afa_block_commit()` -> `mlxsw_afa_block_destroy()`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_actions.h`
- Purpose: public interface for the flexible ACL action framework.
- Important symbols: `struct mlxsw_afa_ops` defines the hardware/backend hooks for KVDL sets, forwarding entries, counters, mirrors, policers, and samplers; `mlxsw_afa_create()` / `destroy()` manage the global context; `mlxsw_afa_block_*()` manages per-rule chains.
- API surface: append helpers mirror the action types implemented in the `.c` file, including drop/trap/mirror/fwd/VLAN/QoS/counter/FID/ignore/mcrouter/IP/L4 port/police/sampler.
- Integration role: callers supply platform-specific allocation/programming callbacks and use the block API to assemble encoded action programs without touching raw action layouts.
- Risks: `mlxsw_afa_cookie_lookup()` explicitly requires RCU-safe use from callers; `dummy_first_set` alters first-set semantics and matters for any code using `mlxsw_afa_block_first_kvdl_index()`; append helpers may allocate backing resources before later encoding steps fail, so error unwinding depends on the block resource list.
- Study notes: treat this header as the contract and the `.c` file as the reference implementation of its ownership rules.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_keys.c`
- Purpose: flexible ACL key selection and encoding. It stores requested match elements in an internal scratch layout, picks a minimal set of hardware key blocks covering those elements, caches that selection, and emits encoded key/mask blocks.
- Important symbols: `mlxsw_afk_element_infos[]` defines the internal storage geometry for each logical key element; `struct mlxsw_afk_key_info` records the chosen block set and element-to-block mapping; `mlxsw_afk_picker()` is the greedy block-selection algorithm; `mlxsw_afk_encode()` emits hardware-formatted key and mask blocks.
- Selection logic: requested elements are tracked in `struct mlxsw_afk_element_usage`; the picker counts per-block “hits”, repeatedly chooses the block covering the most remaining elements, subtracts those hits, then emits high-entropy blocks first in `mlxsw_afk_keys_fill()`.
- Encoding model: values are first written into internal storage with `mlxsw_afk_values_add_u32()` / `_add_buf()`, then copied from storage into actual block layout using the block’s `struct mlxsw_afk_element_inst`; `u32_key_diff` supports hardware encodings that need a numeric adjustment.
- Dependencies visible here: `item.h` storage helpers, bitmap/list/refcount utilities, and caller-provided `struct mlxsw_afk_ops` block layouts plus encode/clear callbacks.
- Integration role: this is the common matcher-side companion to flexible actions; higher ACL code can request semantic fields instead of manually packing hardware blocks.
- Risks: the picker is greedy rather than exhaustive, so optimality is heuristic within the available block set; if `max_blocks` is too small, key-info creation fails; element/block consistency is only `WARN_ON()`-validated at create time.
- Study notes: read `mlxsw_afk_key_info_get()` and `mlxsw_afk_encode()` together; the first decides block topology, the second applies concrete values to that topology.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_keys.h`
- Purpose: public definitions for flexible ACL key elements, block descriptors, element-usage bitmaps, key-info handles, and encoding helpers.
- Important symbols: `enum mlxsw_afk_element` enumerates logical match fields; `struct mlxsw_afk_element_inst` describes where one logical element lives inside a hardware block; `struct mlxsw_afk_block` groups instances under a hardware encoding ID; `struct mlxsw_afk_ops` lets a backend define its block repertoire and encoding hooks.
- Configuration details: `MLXSW_AFK_ELEMENT_STORAGE_SIZE` fixes the internal scratchpad size; helper macros generate element metadata and block descriptors; `mlxsw_afk_element_usage_*()` provides the small bitmap API used by the picker.
- Integration role: this is the schema/contract used by backend-specific ACL code to describe hardware key layouts and by common code to request/encode keys.
- Risks: the comment explicitly warns that adding elements may require increasing `MLXSW_AFK_ELEMENT_STORAGE_SIZE`; subset checks are manual bitmap scans rather than richer validation; `avoid_size_check` exists, so some block definitions intentionally bypass normal geometry checks.
- Study notes: understand the difference between element “info” (internal storage layout) and element “inst” (placement in a concrete hardware block).

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_env.c`
- Purpose: environment/module management for optics and line cards. It handles EEPROM reads/writes, module info discovery, temperature thresholds, overheat events, power mode policy, reset, and per-module cached state.
- Important symbols: `struct mlxsw_env` owns per-slot arrays of `struct mlxsw_env_line_card`; each module has `struct mlxsw_env_module_info` with overheat counters, module type, port usage counts, and power policy; `mlxsw_env_init()` wires event listeners and linecard callbacks.
- Event flow: MTWE events update module overheat state/counters asynchronously on the ordered workqueue; PMPE plug events re-enable temperature monitoring after module insertion; linecard active/inactive callbacks re-query module counts/types and reapply cached power policies.
- EEPROM/power handling: reads and writes go through `MCIA`; module power mode changes sequence disable -> PMMP low-power override -> re-enable; policy `AUTO` switches to high power when the first mapped port goes administratively up and back to low power when the last one goes down.
- Dependencies visible here: ethtool module APIs, SFP/QSFP/CMIS identifier parsing, many mlxsw registers (`MCIA`, `MTMP`, `MTWE`, `PMPE`, `PMMP`, `PMAOS`, `MGPIR`, `PMTM`, `MCION`, `MCAM`), and linecard event registration from the core.
- Integration role: this is the transceiver-facing service layer used by port/ethtool code and tied into the linecard subsystem so modular systems behave like one consistent module-management domain.
- Risks: state is split between live hardware and cached per-module policy, so inactive line cards defer hardware application; locking is essential because event work mutates module state; `mlxsw_env_module_event_disable()` is empty in this subset, so enable/disable symmetry is not implemented here.
- Study notes: follow `mlxsw_env_init()` first, then the power-mode path (`mlxsw_env_module_port_up/down()` plus `mlxsw_env_set_module_power_mode_apply()`), then the MTWE/PMPE work handlers.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_env.h`
- Purpose: public environment-management API for module EEPROM, temperature, reset, power-mode, overheat counters, and port-to-module lifecycle hooks.
- Important symbols: getters/setters for EEPROM-by-page and power mode, `mlxsw_env_reset_module()`, `mlxsw_env_module_port_map()` / `_unmap()` / `_port_up()` / `_port_down()`, and `mlxsw_env_init()` / `fini()`.
- Integration role: other mlxsw layers can stay agnostic of the register details in `core_env.c` and call this header for optic/module operations and policy notifications.
- Risks: callers must provide correct slot/module indices and, for some APIs, valid `extack` storage; the port map/up/down hooks are part of the power-policy correctness path, so missing calls would desynchronize cached module state from port state.
- Study notes: read this together with `core.h`’s `mlxsw_core_env()` accessor to see how environment services are attached to the broader core object.
