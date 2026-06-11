## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/port.c`
- **Purpose:** Main per-port register programming layer for mv88e6xxx switches: link forcing, speed/duplex, CMODE, VLAN/FID/PVID, mirroring, flooding, pause, policy, EtherType, jumbo, rate limit, and monitor/locking controls.
- **Key symbols:** `mv88e6xxx_port_read/write/wait_bit()` wrap generic register access using `chip->info->port_base_addr`; family-specific helpers gate features by port number and chip model (`mv88e6341_*`, `mv88e6390*_*`, `mv88e6393x_*`); `mv88e6xxx_port_set_speed_duplex()` is the common MAC control encoder, except `mv88e6393x_port_set_speed_duplex()` which reimplements conflicting 2.5G/5G encodings.
- **Dependencies/integration:** Consumes bit definitions from `port.h`, generic bus ops from `chip.h`, global2 writes for monitor destination, hidden-register helpers from `port_hidden.c`, and cached `chip->ports[port].cmode` which SERDES code later consults. Many entry points are intended to be hung off `chip->info->ops`.
- **Risks:** Hardware capability checks are spread across many wrappers, so wrong port/model dispatch can silently return `-EOPNOTSUPP`/`-EINVAL`; CMODE state is cached in software and must stay consistent with hardware; 6393x errata handling forcibly disables EEE on SERDES ports.
- **Study notes:** Read by register-offset groups: status/MAC control first, then VLAN and forwarding state, then policy/EPC/priority mapping. The file is effectively the chip-family compatibility matrix for port features.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/port.h`
- **Purpose:** Central register map and public port API for mv88e6xxx port blocks.
- **Key symbols:** Large set of `#define`s for status/MAC/VLAN/policy/LED/EPC fields; prototypes for all exported port helpers; `mv88e6xxx_port_setup_leds()` is compile-time stubbed out when `CONFIG_NET_DSA_MV88E6XXX_LEDS` is disabled.
- **Dependencies/integration:** Included by most mv88e6xxx submodules; ties software behavior directly to register layout and product IDs such as `MV88E6XXX_PORT_SWITCH_ID_PROD_*`.
- **Risks:** Shared bit positions are overloaded between families (`SPEED_200` vs `SPEED_1000`, CMODE values differing on 6185), so call sites must use the right family helper rather than raw macros.
- **Study notes:** Treat this as the hardware contract for `port.c`; product ID, CMODE, and MAC control macros explain most family-specific branches there.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/port_hidden.c`
- **Purpose:** Accessor layer for undocumented “hidden” port registers used by errata workarounds and debug features.
- **Key symbols:** `mv88e6xxx_port_hidden_write/read()` use reserved register `0x1a` via fixed control/data pseudo-ports; `mv88e6xxx_port_hidden_wait()` polls the busy bit with `mv88e6xxx_port_wait_bit()`.
- **Dependencies/integration:** Uses normal port register accessors from `port.c` and register definitions from `port.h`; currently consumed by logic such as `mv88e6341_port_set_cmode_writable()`.
- **Risks:** Hidden register addressing is manual (`block`, `port`, `reg` packed into control word) and undocumented; misuse can break errata-sensitive hardware state.
- **Study notes:** Small but important: it is the only visible path to reserved register space, so any future errata handling will likely build on this pattern.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/ptp.c`
- **Purpose:** PTP/TAI support: cyclecounter/timecounter setup, PHC registration, fine/time adjustment, overflow maintenance, and external timestamp event capture.
- **Key symbols:** `mv88e6xxx_cc_coeffs` describes timestamp period scaling; `mv88e6xxx_cc_coeff_get()` reads hardware clock period and selects 4/8/10 ns conversion; `mv88e6xxx_ptp_setup/free()` own PHC lifecycle; `mv88e6352_tai_event_work()` polls and emits `PTP_CLOCK_EXTTS` events.
- **Dependencies/integration:** Heavy use of `chip->info->ops->ptp_ops`, `avb_ops`, and `gpio_ops`; integrates with Linux `cyclecounter`, `timecounter`, `ptp_clock_info`, delayed work, and DSA upstream-port discovery for PTP CPU-port routing.
- **Risks:** Timekeeping depends on periodic overflow work for a 32-bit hardware counter; event capture is polling-based, so missed events are explicitly possible; register lock discipline matters because callbacks read/update timecounter state under `mv88e6xxx_reg_lock()`.
- **Study notes:** Split the file into three layers: raw TAI read/write, Linux PHC callbacks, then per-family ops tables (`mv88e6165_ptp_ops`, `mv88e6352_ptp_ops`, `mv88e6390_ptp_ops`).

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/ptp.h`
- **Purpose:** PTP register definitions and feature-gated declarations.
- **Key symbols:** TAI config/status/time offsets, 6165-specific PTP global/per-port registers, `ptp_to_chip()` helper, and exported per-family `mv88e6xxx_ptp_ops`.
- **Dependencies/integration:** Compile-time split on `CONFIG_NET_DSA_MV88E6XXX_PTP`; non-PTP builds get inert inline stubs and empty ops objects.
- **Risks:** Callers must tolerate both real and stubbed implementations depending on Kconfig; register offsets differ notably between 6352-style and 6165-style blocks.
- **Study notes:** Useful as the compact map of which register space `ptp.c` is actually talking to.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/serdes.c`
- **Purpose:** SERDES/PCS helpers for stats, register dumps, IRQ mapping, lane selection, and phylink state decoding.
- **Key symbols:** `mv88e6xxx_pcs_decode_state()` translates BMSR/LPA/vendor PHY status into `phylink_link_state`; `mv88e63xx*_serdes_get_lane()` maps logical ports plus cached CMODE into SERDES lane IDs; `*_get_stats()/get_regs()` expose debug/ethtool data.
- **Dependencies/integration:** Uses `chip->ports[port].cmode` from port configuration, MDIO accessors (`mv88e6xxx_phy_page_read`, `mv88e6xxx_phy_read_c45`), IRQ domains, and phylink/ethtool helpers.
- **Risks:** Lane mapping is entirely CMODE-dependent, so stale software CMODE will misaddress SERDES; some counters are accumulated in software (`mv88e6352_serdes_get_stats()`), while others are raw snapshots (`mv88e6390_serdes_get_stats()`), so semantics differ by family.
- **Study notes:** The lane-selection functions are the critical integration point with `port_set_cmode()`. Read those before the stats/dump helpers.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/serdes.h`
- **Purpose:** SERDES register map, lane constants, PCS status bit definitions, and exported helper prototypes.
- **Key symbols:** Interrupt/status registers for 6352/6390/6393x SERDES blocks, lane IDs (`MV88E6390_PORT9_LANE*`, etc.), `mv88e6xxx_serdes_get_lane()` and `mv88e6xxx_serdes_irq_mapping()` inline dispatchers.
- **Dependencies/integration:** Public contract for `serdes.c` and PCS implementations declared as `extern const struct mv88e6xxx_pcs_ops ...`.
- **Risks:** Family-specific register spaces overlap conceptually but not numerically; inline dispatch returns `-EOPNOTSUPP`/`0` when ops are absent, so callers must distinguish “unsupported” from “no lane”.
- **Study notes:** Good reference for decoding the `status` word consumed by `mv88e6xxx_pcs_decode_state()`.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/smi.c`
- **Purpose:** Selects and implements the switch management transport: direct MDIO addressing, dual-direct addressing, or indirect command/data windowing.
- **Key symbols:** `mv88e6xxx_smi_direct_*`, `mv88e6xxx_smi_indirect_*`, and `mv88e6xxx_smi_init()` which chooses `chip->smi_ops` based on `dual_chip`, `multi_chip`, and `sw_addr`.
- **Dependencies/integration:** Uses nested mdiobus accessors and the SMI command/data register format from `smi.h`; higher-level register read/write paths depend on `chip->smi_ops`.
- **Risks:** Addressing mode is strap/config dependent; choosing the wrong ops table breaks all register access. Indirect mode assumes command busy state is clear on entry and exit.
- **Study notes:** This is the transport abstraction boundary below `mv88e6xxx_read/write`; direct and indirect paths are intentionally parallel.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/smi.h`
- **Purpose:** SMI command/data register definitions plus inline wrappers for active bus ops.
- **Key symbols:** `MV88E6XXX_SMI_CMD_*` mode/op/address masks, `mv88e6xxx_smi_init()`, and wrappers `mv88e6xxx_smi_read/write()`.
- **Dependencies/integration:** Depends on `chip->smi_ops` being populated by `smi.c`.
- **Risks:** The wrappers return `-EOPNOTSUPP` if ops are absent; callers must have initialized SMI first.
- **Study notes:** Minimal header; most value is in understanding the indirect command encoding consumed by `smi.c`.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/switchdev.c`
- **Purpose:** Bridges hardware “miss violation” events into Linux switchdev notifications by recovering the VLAN/FID context.
- **Key symbols:** `mv88e6xxx_find_vid()` walks the VTU under register lock; `mv88e6xxx_handle_miss_violation()` emits `SWITCHDEV_FDB_ADD_TO_BRIDGE` with `locked = true`.
- **Dependencies/integration:** Uses VTU walking APIs, DSA port/bridge helpers, switchdev notifiers, and RTNL locking.
- **Risks:** Notification depends on finding a VID for the FID; no bridge port means `-ENODEV`; bridge/VTU state races are managed only by register lock plus RTNL around notifier delivery.
- **Study notes:** Narrow integration shim, but important for userspace visibility of port-lock/FDB violation behavior.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/switchdev.h`
- **Purpose:** Export header for switchdev miss-violation handling.
- **Key symbols:** Single prototype `mv88e6xxx_handle_miss_violation()`.
- **Dependencies/integration:** Depends on `chip.h` types and is intended for callers handling ATU violation interrupts/events.
- **Risks:** None in the header itself; semantics live entirely in `switchdev.c`.
- **Study notes:** Very small API surface.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcam.c`
- **Purpose:** Hardware TCAM entry management: low-level page load/read/flush plus ordered software tracking of installed classifier rules.
- **Key symbols:** `mv88e6xxx_tcam_entry_add/del/find()`, `mv88e6xxx_tcam_insert_entry()` for priority ordering and hardware slot shifting, and family backends `mv88e6390_tcam_entry_add()` / `mv88e6393_tcam_entry_add()`.
- **Dependencies/integration:** Uses `chip->info->tcam_addr`, `chip->info->ops->tcam_ops`, and a `chip->tcam.entries` list; designed to serve `tcflower.c`.
- **Risks:** Entry reordering is destructive and multi-step; failures during move/add can leave software and hardware partially diverged. The 6393 path hardwires TCAM extension block 0/port 0.
- **Study notes:** Separate concerns: software list ordering first, then hardware page programming. Page 0/1 hold match bytes; page 2 holds ingress action fields.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcam.h`
- **Purpose:** TCAM public API and helper macros for match-key construction.
- **Key symbols:** `PAGE0_MATCH_SIZE`, `PAGE1_MATCH_SIZE`, DPV mode constants, `mv88e6xxx_tcam_match_set()` and `__mv88e6xxx_tcam_match_set()` for byte-range match programming.
- **Dependencies/integration:** Assumes `struct mv88e6xxx_tcam_key` / `entry` are defined elsewhere in `chip.h`; exported ops objects for 6390/6393.
- **Risks:** `mv88e6xxx_tcam_match_set()` relies on `TCAM_MATCH_SIZE` being correct at compile time; misuse of offsets silently corrupts key layout without the macro’s bounds check.
- **Study notes:** The macro is the key convenience layer used by flower parsing.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcflower.c`
- **Purpose:** Minimal tc flower offload path onto mv88e6xxx TCAM, currently for basic IPv4 key matching plus `TRAP` action.
- **Key symbols:** `mv88e6xxx_flower_parse_key()` supports only `BASIC`, `CONTROL`, and `IPV4_ADDRS` dissector keys; `mv88e6xxx_cls_flower_add/del()` manage TCAM entries keyed by classifier cookie; `mv88e6xxx_flower_teardown()` frees software state.
- **Dependencies/integration:** Consumes Linux flow dissector/action APIs, DSA upstream-port discovery, TCAM APIs from `tcam.c`, and `mv88e6xxx_has_tcam(chip)`.
- **Risks:** Action support is intentionally narrow (`FLOW_ACTION_TRAP` only); ingress argument is unused; teardown only frees list nodes and does not visibly flush hardware entries here.
- **Study notes:** Good place to see the software-to-hardware mapping: parsed packet fields become `frame_data/frame_mask`, source port vector becomes `spv/spv_mask`, and trap becomes DPV replacement to CPU port.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcflower.h`
- **Purpose:** Export header for flower offload entry points.
- **Key symbols:** `mv88e6xxx_cls_flower_add()`, `mv88e6xxx_cls_flower_del()`, `mv88e6xxx_flower_teardown()`.
- **Dependencies/integration:** Intended for DSA/switch driver tc hooks.
- **Risks:** None in header; capability limits are in `tcflower.c`.
- **Study notes:** Small API, but indicates tc offload support is deliberately isolated from the broader port code.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/trace.c`
- **Purpose:** Tracepoint instantiation unit for mv88e6xxx trace events.
- **Key symbols:** `#define CREATE_TRACE_POINTS` before including `trace.h`.
- **Dependencies/integration:** Standard kernel tracepoint pattern; causes concrete tracepoint definitions to be emitted exactly once.
- **Risks:** Multiple translation units defining `CREATE_TRACE_POINTS` for the same header would break the build, but this file is the designated owner.
- **Study notes:** No runtime logic; purely build/link machinery.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/trace.h`
- **Purpose:** Declares trace events for ATU and VTU violation reporting.
- **Key symbols:** Event classes `mv88e6xxx_atu_violation` and `mv88e6xxx_vtu_violation`, plus concrete events for member/miss/full violations.
- **Dependencies/integration:** Uses kernel tracepoint macros, `dev_name()`, MAC formatting (`%pM`), and local `TRACE_INCLUDE_PATH .` convention.
- **Risks:** Trace ABI is source-defined here; field names/types become the stable event payload shape for tooling.
- **Study notes:** Useful for correlating runtime violation handling with switchdev code and interrupt paths elsewhere.

## `sources/bpf-next/drivers/net/dsa/mxl862xx/Kconfig`
- **Purpose:** Build-time enablement for the MaxLinear MxL862xx DSA driver.
- **Key symbols/config:** `CONFIG_NET_DSA_MXL862` tristate, depends on `NET_DSA`, selects `CRC16` and `NET_DSA_TAG_MXL_862XX`.
- **Dependencies/integration:** Pulls in the tagging driver automatically and documents the supported switch variants.
- **Risks:** Driver support is gated entirely on this symbol; `CRC16` selection matches payload integrity logic visible in `mxl862xx-host.c`.
- **Study notes:** Confirms the driver expects a dedicated DSA tag format and CRC-enabled host protocol.

## `sources/bpf-next/drivers/net/dsa/mxl862xx/Makefile`
- **Purpose:** Object composition for the MxL862xx driver.
- **Key symbols/config:** `mxl862xx_dsa-y := mxl862xx.o mxl862xx-host.o`; final module/built-in object is `mxl862xx_dsa.o`.
- **Dependencies/integration:** Only two source files are compiled from the visible subset into this driver.
- **Risks:** None in content; useful for scoping which compilation units form the runtime driver from this subset.
- **Study notes:** Confirms `mxl862xx-host.c` is not a utility library but a core part of the driver object.

## `sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-api.h`
- **Purpose:** Firmware/host API schema for MxL862xx command payloads.
- **Key symbols:** Many `__packed` structs with explicit little-endian fields (`__le16/__le32/__le64`) for MAC table, bridge, bridge-port, QoS meter, extended VLAN, VLAN filter, special-tag, STP, firmware-version, and RMON operations; enums define protocol values and bitmasks.
- **Dependencies/integration:** This header is the ABI contract consumed by `mxl862xx_api_wrap()` callers; `linux/if_ether.h` and `linux/bits.h` support MAC sizes and bit macros.
- **Risks:** Structure packing and endianness are critical; any field layout drift breaks firmware interoperability. The API surface is large, so unsupported firmware versions are a likely integration hazard.
- **Study notes:** Read as a wire-format definition, not a normal in-kernel data model. The comments are unusually strong and likely derived from vendor documentation/SDK semantics.

## `sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-cmd.h`
- **Purpose:** Numeric command ID map for the MxL862xx firmware mailbox protocol.
- **Key symbols:** MMD register window constants, command “magic” base ranges, and fully composed opcodes such as `MXL862XX_MAC_TABLEENTRYADD`, `MXL862XX_EXTENDEDVLAN_SET`, `SYS_MISC_FW_VERSION`.
- **Dependencies/integration:** Used with `mxl862xx_api_wrap()` / `mxl862xx_issue_cmd()` to identify firmware operations.
- **Risks:** Command IDs are firmware ABI; mismatch with the actual firmware image would fail silently as generic I/O or command errors.
- **Study notes:** Pair this file with `mxl862xx-api.h`: one defines payload layouts, the other defines the operation numbers.

## `sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-host.c`
- **Purpose:** MDIO-host transport for the MxL862xx firmware command interface, including CRC-protected command issuance, payload transfer, reset, and CRC fault handling.
- **Key symbols:** `mxl862xx_crc6_*()` encode/verify the control/length header format; `mxl862xx_issue_cmd()` sends one firmware command and validates header CRC; `mxl862xx_api_wrap()` transfers payload data plus CRC16, optionally batching through `SET_DATA`/`GET_DATA` commands and optimizing zero-filled payloads with `RST_DATA`; `mxl862xx_crc_err_work_fn()` forcibly shuts down CPU conduits on CRC faults.
- **Dependencies/integration:** Uses C45 vendor MDIO registers, the driver-private `struct mxl862xx_priv`, `crc16`, `readx_poll_timeout`, workqueues, DSA CPU-port iteration, and command IDs/payload schemas defined elsewhere.
- **Risks:** Transport correctness depends on two CRC layers: CRC-6 for control/length and CRC-16 for payload. Errors are collapsed to `-EIO`, so firmware-specific failure detail is mostly lost. The CRC fault path is intentionally drastic and closes all conduits.
- **Study notes:** This is the most ABI-sensitive file in the MxL862xx subset. The detailed comments explain the packed header encoding and odd-byte payload/CRC placement; those are the core behaviors to preserve.

## `sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-host.h`
- **Purpose:** Public interface for the MxL862xx host-transport layer.
- **Key symbols:** `mxl862xx_host_init()`, `mxl862xx_host_shutdown()`, `mxl862xx_api_wrap()`, `mxl862xx_reset()`.
- **Dependencies/integration:** Consumed by the main driver code through `struct mxl862xx_priv`.
- **Risks:** The API is thin; most behavioral assumptions live in `mxl862xx-host.c`, especially locking and CRC error handling.
- **Study notes:** Good entry list for tracing how higher-level driver code reaches the firmware mailbox transport.
