## `sources/bpf-next/drivers/net/dsa/microchip/ksz9477.c`
Purpose: main DSA datapath/control implementation for KSZ9477-family switches. It wraps low-level regmap/register access into switch operations for MTU, VLAN/FDB/MDB, MIB, PHY/PCS, CPU-port setup, mirroring, HSR, aging, and reset/setup sequencing.

Important symbols/configuration:
- Register helpers `ksz_cfg`, `ksz_port_cfg`, `ksz9477_cfg32`, `ksz9477_port_cfg32` centralize masked writes against 8/16/32-bit regmaps.
- VLAN table path uses `REG_SW_VLAN_*`, `VLAN_START`, `vlan_mutex`, and `dev->vlan_cache[vid]`; `ksz9477_wait_vlan_ctrl_ready()` is the synchronization point.
- ALU/FDB/MDB path uses `REG_SW_ALU_*`, `REG_SW_ALU_STAT_CTRL__4`, `alu_mutex`, `ksz9477_wait_alu_ready()`, `ksz9477_wait_alu_sta_ready()`, and `ksz9477_convert_alu()`.
- PCS/SGMII emulation is implemented by `ksz9477_pcs_read`, `ksz9477_pcs_write`, `ksz9477_pcs_create`; it synthesizes IDs and patches BMCR/advertisement behavior to satisfy phylink/XPCS expectations.
- Setup/reset path includes `ksz9477_reset_switch`, `ksz9477_setup`, `ksz9477_config_cpu_port`, `ksz9477_port_setup`, `ksz9477_enable_stp_addr`, `ksz9477_switch_init/exit`.
- Per-port runtime features include VLAN filtering/add/del, FDB/MDB add/del/dump, mirror add/del, MIB freeze/read/init, HSR join/leave, half-duplex errata monitoring, and CBS credit increment programming.

Dependencies:
- Linux DSA/phylink/switchdev/bridge/VLAN/PHY APIs.
- `ksz_common.h` for `struct ksz_device`, port info, common read/write helpers, chip metadata, and DSA integration hooks.
- `ksz9477_reg.h` for the register map and bit definitions.
- ACL support hooks into `ksz9477_port_acl_init()` and related helpers declared in the header and implemented separately.

Integration role:
- This is the family-specific backend wired into generic KSZ common code. Bus drivers allocate/register the device; this file supplies the chip behavior once regmaps exist.
- It translates Linux switch abstractions into hardware table operations and port register programming, especially for VLAN/ALU tables and special host/SGMII handling.

Risks:
- Many operations rely on short polling timeouts; failures return partial configuration state after some writes have already occurred.
- VLAN filtering toggles global `SW_VLAN_ENABLE`; per-port calls can have switch-wide effect.
- `ksz9477_change_mtu()` only updates the CPU port, so non-CPU-port callers silently no-op.
- FDB/MDB mutation logic updates shared hardware tables under mutexes, but correctness depends on table contents remaining coherent with software assumptions.
- PCS emulation mutates cached `struct ksz_port` link state during reads/writes; subtle phylink interactions are possible.
- Errata handling is advisory except for some register tweaks; half-duplex faults may still leave the switch impaired.

Study notes:
- Read in this order: reset/setup, CPU-port configuration, VLAN table helpers, ALU/FDB/MDB helpers, PCS emulation.
- Note repeated hardware pattern: program index/data registers, set START|READ/WRITE, poll until START clears, then read/write payload.
- Reserved multicast/STP address handling is not generic; it rewrites factory entries to ensure the configured CPU port receives frames such as PTP-related reserved multicast.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz9477.h`
Purpose: public family header for KSZ9477-specific operations, plus ACL data structures and function prototypes shared across implementation units.

Important symbols/configuration:
- Exposes switch operation entry points such as `ksz9477_setup`, `ksz9477_reset_switch`, `ksz9477_config_cpu_port`, VLAN/FDB/MDB helpers, PHY accessors, HSR hooks, and PCS creation.
- ACL-related limits are fixed here: `KSZ9477_ACL_ENTRY_SIZE` is 18 bytes and `KSZ9477_ACL_MAX_ENTRIES` is 16.
- ACL software cache types:
  - `struct ksz9477_acl_entry`: raw 18-byte entry plus `cookie` and `prio`.
  - `struct ksz9477_acl_entries`: fixed array and `entries_count`.
  - `struct ksz9477_acl_priv`: per-port ACL container.

Dependencies:
- Includes `net/dsa.h` and `ksz_common.h`; all prototypes depend on shared `struct ksz_device`, DSA types, and Linux traffic-control/flow types.

Integration role:
- This is the contract between the core driver file, ACL implementation, flower offload implementation, and bus drivers/common layer.
- It makes the ACL subsystem a first-class per-port extension through `acl_priv`-backed helpers.

Risks:
- The header exposes a broad surface; callers must respect sequencing assumptions not encoded in types, especially around ACL cache initialization and PCS creation.
- ACL constants hard-code hardware table sizes, so any family variant mismatch would break assumptions across multiple compilation units.

Study notes:
- Treat this file as the map of subsystem boundaries: main switch ops, ACL ops, TC flower hooks, and PCS setup are all split across separate C files but tied together here.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz9477_acl.c`
Purpose: implements the KSZ9477 per-port ACL software model and hardware programming path, including rule construction, block movement/sorting, enable/disable, and writeback to the switch ACL table.

Important symbols/configuration:
- ACL byte layout is modeled explicitly through `enum ksz9477_acl_port_access` and register-field macros for mode (`KSZ9477_ACL_MD_*`), enable (`KSZ9477_ACL_ENB_*`), source/destination, equality, and action priority mode.
- `ksz9477_acl_set_reg()` is the core serializer: it writes a logical ACL byte and updates byte-enable bytes at offsets `0x10/0x11`.
- Rule validity and block structure are enforced by `ksz9477_acl_is_valid_matching_rule()` and `ksz9477_acl_get_cont_entr()`, which interpret RuleSet linkage (`entry[E]/entry[F]`) as a contiguous block contract.
- Reordering is handled by `ksz9477_acl_update_linkage()`, `ksz9477_acl_move_entries_*()`, `ksz9477_acl_move_entries()`, `ksz9477_swap_acl_blocks()`, and `ksz9477_sort_acl_entries()`.
- Hardware sync path is `ksz9477_acl_wait_ready()` -> `ksz9477_acl_entry_write()` -> `ksz9477_acl_write_list()`.
- Port control is toggled by `ksz9477_acl_port_enable()` / `ksz9477_acl_port_disable()`.
- Current rule-building support is L2-focused via `ksz9477_acl_matching_rule_cfg_l2()`, `ksz9477_acl_action_rule_cfg()`, `ksz9477_acl_processing_rule_set_action()`, and `ksz9477_acl_match_process_l2()`.

Dependencies:
- `ksz9477.h` for ACL structs/prototypes, `ksz9477_reg.h` for port ACL/prio/auth registers, and `ksz_common.h` for per-port I/O helpers and device layout.
- Uses kernel bitops/field macros and dev logging heavily.

Integration role:
- This file provides the in-memory ACL table that TC flower code edits before writing to hardware.
- `ksz9477_port_setup()` in the main driver initializes per-port ACL state through `ksz9477_port_acl_init()`, so ACL hardware is explicitly zeroed and made predictable during port bring-up.

Risks:
- Complex-rule support assumes contiguous linked entries only; fragmented RuleSets are rejected.
- Sorting is effectively block-based bubble sort on the software cache, so correctness depends on linkage metadata staying internally consistent.
- Removal/writeback uses sentinel byte-enable values (`0xff`) to force zeroing stale hardware entries; that is subtle and easy to break if entry layout rules change.
- No visible locking protects ACL cache mutation here; safety depends on higher-level serialization from callers.
- `ksz9477_acl_write_list()` mixes “active count” semantics with raw entry byte-enable state, so partially initialized cache entries would be dangerous.

Study notes:
- The most important concept is that one logical ACL rule may span multiple hardware entries, with the first entry acting as the processing/action anchor and RuleSet bitmap owner.
- Follow the software lifecycle: init empty cache -> add match entries -> attach action on first entry -> sort by priority -> write all entries to hardware.
- The comments are unusually detailed and largely define the hardware ABI for ACL bytes.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz9477_i2c.c`
Purpose: I2C transport driver for the KSZ9477 family. It creates bus-specific regmaps, allocates `struct ksz_device`, associates chip metadata from device-tree match data, and hands control to the common KSZ switch registration path.

Important symbols/configuration:
- `KSZ_REGMAP_TABLE(ksz9477, not_used, 16, 0, 0);` materializes the family regmap configuration table used during probe.
- `ksz9477_i2c_probe()` allocates the switch object, copies `chip_id` from matched `ksz_chip_data`, initializes all regmaps with a shared `regmap_mutex`, propagates platform data and IRQ, then calls `ksz_switch_register(dev)`.
- OF match table `ksz9477_dt_ids[]` maps multiple compatibles (`ksz9477`, `ksz9896`, `ksz9897`, `ksz9893`, `ksz9563`, `ksz8563`, `ksz8567`, `ksz9567`, `lan9646`) to `ksz_switch_chips[...]`.
- PM hooks are delegated to generic `ksz_switch_suspend` / `ksz_switch_resume`.

Dependencies:
- Linux I2C, regmap, module, device-tree, and PM APIs.
- `ksz_common.h` for `ksz_switch_alloc/register/remove/shutdown`, chip tables, and device definition.

Integration role:
- This file is only the transport/binding layer; all switch semantics live in the common core plus family-specific `ksz9477*.c`.
- It bridges OF-compatible strings and I2C-discovered devices to the main DSA driver stack.

Risks:
- Probe requires `device_get_match_data()`; non-DT or mismatched instantiation without match data fails with `-EINVAL`.
- Any regmap init failure aborts probe before registration; all register access assumptions downstream depend on this setup being correct.
- The transport driver does not do family-specific validation beyond copying `chip_id`; deeper compatibility checks must occur elsewhere.

Study notes:
- This file is useful mainly for understanding object lifetime and how chip variants select the same family backend over I2C.
- `remove` and `shutdown` are intentionally distinct: shutdown calls `ksz_switch_shutdown()` and clears clientdata to avoid reuse during poweroff/reboot paths.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz9477_reg.h`
Purpose: hardware register/bitfield definition header for the KSZ9477-family switch core. It is the ABI map for all other source files in this subset.

Important symbols/configuration:
- Global switch control space: chip IDs, reset, interrupt masks/status, global serial/output control, MTU, LUE, MAC control, QM control, VLAN table, ALU, HSR, and PTP blocks.
- Per-port address translation uses `PORT_CTRL_ADDR(port, addr)`, which is the key macro that maps logical port-local offsets into absolute register addresses.
- Port blocks define PHY, SGMII, MAC, MIB, ACL, policing/WRED, shaping, queue management, VLAN membership, and LUE/PTP registers.
- Aliases such as `P_BCAST_STORM_CTRL`, `P_PRIO_CTRL`, `P_MIRROR_CTRL`, `S_MIRROR_CTRL`, `S_FLUSH_TABLE_CTRL` normalize naming across driver code.
- Fixed hardware capacities are encoded here, e.g. `TOTAL_PORT_NUM`, `KSZ9477_COUNTER_NUM`, `ACL_TABLE_LEN`, `PRIO_QUEUES`, `RX_PRIO_QUEUES`, `MAX_TIMESTAMP_EVENT_UNIT`.

Dependencies:
- Uses kernel macros like `BIT`, `GENMASK`; otherwise it is a pure definition header consumed by the family driver code.

Integration role:
- Every register touch in the implementation files depends on these offsets and bitfields; changing this file effectively changes the device ABI the driver targets.
- It also encodes subtle family semantics used by errata handling and feature support, such as SGMII vendor-MII registers, reserved multicast/HSR tables, and ACL register layout.

Risks:
- Dense macro surface means a single wrong bit/offset propagates widely.
- Some definitions represent overloaded or family-dependent behavior; the C code must supply the variant gating correctly.
- Aliases like `SW_FLUSH_DYN_MAC_TABLE` being mapped onto another bit (`SW_FLUSH_MSTP_TABLE`) are easy to misread without the surrounding hardware context.

Study notes:
- Use this header alongside the C files; many functions are simple state machines around these constants.
- The most relevant clusters for this subset are VLAN/ALU/HSR/PTP global registers, per-port MIB/ACL/QM blocks, and the SGMII vendor-MII register set.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz9477_tc_flower.c`
Purpose: TC flower offload frontend for KSZ9477 ACL hardware. It parses a narrow subset of flower matches/actions, translates them into ACL cache entries, sorts them by priority, and programs hardware through the ACL subsystem.

Important symbols/configuration:
- Supported keys are limited in `ksz9477_flower_parse_key()` to `FLOW_DISSECTOR_KEY_BASIC`, `FLOW_DISSECTOR_KEY_ETH_ADDRS`, and control metadata checks.
- L2 parsing in `ksz9477_flower_parse_key_l2()` supports exact EtherType and exact source/destination MAC matches only; masks must be full masks.
- `KSZ9477_MAX_TC` caps action priority to 7.
- Actions supported by `ksz9477_flower_parse_action()` are effectively only `FLOW_ACTION_PRIORITY`; `hw_tc` via `classid` is rejected.
- Add path: `ksz9477_cls_flower_add()` chooses the initial action-entry index, parses keys, attaches action, sorts ACL entries, then calls `ksz9477_acl_write_list()`.
- Delete path: `ksz9477_cls_flower_del()` removes all entries matching a cookie and rewrites the list.

Dependencies:
- Built directly on the ACL subsystem from `ksz9477_acl.c`.
- Depends on Linux flow dissector / tc flower APIs, plus DSA switch plumbing and extack reporting.

Integration role:
- This is the user-facing programmable classification layer for the family driver, but only for ingress ACL-style QoS priority rewrites based on L2 headers.
- It does not touch hardware directly; it edits the per-port ACL cache defined in the ACL module.

Risks:
- Feature coverage is intentionally narrow; unsupported keys/actions fail with extack, not fallback translation.
- Complex match expansion for simultaneous source and destination MAC consumes two ACL entries, so table exhaustion can happen quickly.
- There is no visible rollback if key parsing succeeds and action parsing later fails; partially staged cache state depends on caller behavior and entry accounting.
- `ingress` is accepted by the API but not used in the visible logic.

Study notes:
- The file is best read as a policy/validation layer above `ksz9477_acl.c`.
- Exact-match L2 classification plus priority rewrite is the only implemented offload path visible here; no VLAN/IP/L4 flower offload is present in this subset.
