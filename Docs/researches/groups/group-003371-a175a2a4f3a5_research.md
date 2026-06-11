## `sources/bpf-next/drivers/thunderbolt/tb_msgs.h`
- Purpose: protocol/ABI header for Thunderbolt control-channel traffic. It defines wire-format packet layouts for config-space access, ICM management messages across controller generations, USB4 switch ops, and XDomain packets.
- Important symbols: `enum tb_cfg_space`, `enum tb_cfg_error`, `struct tb_cfg_header`, `struct tb_cfg_address`, `cfg_*_pkg` structs, `enum icm_pkg_code`/`enum icm_event_code`, generation-specific `icm_fr_*`, `icm_ar_*`, `icm_tr_*`, `icm_usb4_switch_op`, and XDomain types such as `struct tb_xdp_header`, `tb_xdp_properties_response`, `enum tb_xdp_error`.
- Configuration/ABI details: nearly every packet is `__packed` and uses C bitfields, so layout is tightly coupled to hardware protocol expectations. Lengths are frequently encoded in dwords. `TB_XDP_PROPERTIES_MAX_DATA_LENGTH` derives maximum payload from a 256-byte packet budget.
- Dependencies: `linux/types.h`, `linux/uuid.h`, and kernel bit macros like `BIT()`/`GENMASK()` used by flag definitions. Consumers must provide helpers like route extraction and packet typing.
- Integration role: shared contract for message encode/decode, tracing, controller interaction, security flows (approve/challenge/add key), USB4 switch operations, and XDomain property exchange.
- Risks: packed bitfields are compiler/endianness sensitive; comments note unknown/reserved fields and protocol quirks; unions for success/error overlays require callers to discriminate by packet type/status correctly.
- Study notes: treat this file as the Thunderbolt message schema map. The generational split is important: Falcon Ridge/Alpine Ridge/Titan Ridge/USB4 each extend the same control framework with slightly different packet bodies.

## `sources/bpf-next/drivers/thunderbolt/tb_regs.h`
- Purpose: register map and config-space schema for Thunderbolt/USB4 switches, ports, capabilities, adapters, hop tables, TMU, plug events, and link controllers.
- Important symbols: `TB_ROUTE_SHIFT`, `TB_MAX_CONFIG_RW_LENGTH`, capability enums (`tb_switch_cap`, `tb_port_cap`), core headers (`tb_regs_switch_header`, `tb_regs_port_header`, `tb_regs_hop`), port type enum `tb_port_type`, and many register-field macros such as `ROUTER_CS_*`, `TMU_*`, `LANE_ADP_*`, `ADP_DP_*`, `TB_LC_*`.
- Configuration details: offsets are expressed in config-space dwords; almost all field interpretation is via masks/shifts. Several structs document exact DWORD layouts, especially switch/port headers and capability blocks.
- Dependencies: `linux/types.h`; consumers rely heavily on `FIELD_PREP`, `GENMASK`, `BIT`, and low-level config read/write helpers from the wider Thunderbolt driver.
- Integration role: foundational hardware definition layer used by TMU control, tunnel credit setup, DP/USB3/PCIe adapter management, router ops, and topology parsing.
- Risks: duplicate-looking register names exist for different contexts (`ADP_DP_CS_8` appears twice); unknown/reserved bits are common; incorrect mask/shift use would corrupt hardware programming. `TB_MAX_CONFIG_RW_LENGTH` includes a FIXME, so upper-bound assumptions are intentionally conservative.
- Study notes: this is the companion to `tb_msgs.h`: `tb_msgs.h` describes packets on the control channel, while `tb_regs.h` describes the target register/config spaces those packets manipulate.

## `sources/bpf-next/drivers/thunderbolt/test.c`
- Purpose: KUnit coverage for Thunderbolt path walking, tunnel construction, DMA matching, credit allocation, and property-directory parsing/formatting/copying.
- Important symbols/helpers: synthetic topology builders `alloc_switch()`, `alloc_host()`, `alloc_dev_default()`, USB4 variants, and many `tb_test_*` cases. Shared expectation structs `port_expectation` and `hop_expectation` make path assertions explicit.
- Dependencies: KUnit, `linux/idr.h`, and driver interfaces from `"tb.h"` and `"tunnel.h"` such as `tb_path_alloc()`, `tb_tunnel_alloc_*()`, `tb_tunnel_match_dma()`, `tb_property_parse_dir()`, `tb_next_port_on_path()`.
- Integration role: executable specification for routing semantics, bonded vs non-bonded lane selection, tunnel path length/composition, and credit accounting across PCIe/DP/USB3/DMA. It also validates the XDomain-style property block parser/formatter using `root_directory`.
- Risks/gaps: tests use hand-built fake switches/ports and direct field initialization, so they validate algorithmic behavior more than real hardware side effects. Coverage shown here is strong for topology logic and credits, but not for TMU or tracepoints.
- Study notes: this file is the best high-level guide to expected tunnel/path behavior. The route constants (`0x301`, `0x503070701`, etc.) are especially useful for understanding how route encoding maps to tree topology.

## `sources/bpf-next/drivers/thunderbolt/tmu.c`
- Purpose: implements Thunderbolt Time Management Unit mode detection, configuration, enable/disable flows, and USB4 local-time posting.
- Important symbols: `tmu_rates[]`, `tmu_params[]`, `tb_switch_tmu_init()`, `tb_switch_tmu_post_time()`, `tb_switch_tmu_disable()`, `tb_switch_tmu_enable()`, `tb_switch_tmu_configure()`, plus many helpers for per-switch/per-port register programming.
- Configuration logic: TMU modes include off, low-res uni, HiFi uni, HiFi bi, and enhanced MedRes uni. Mode support is inferred from router version and `UCAP`/enhanced capability bits. Register programming uses offsets/masks from `tb_regs.h`.
- Dependencies: `linux/delay.h`, `"tb.h"`, and low-level helpers like `tb_sw_read/write`, `tb_port_read/write`, topology helpers (`tb_upstream_port`, `tb_switch_parent`, `tb_switch_is_usb4`, `usb4_switch_version`), and logging macros.
- Integration role: policy/mechanism layer for time synchronization between routers. It ties hardware register sequences to topology-aware state transitions and exposes the main control entry points other Thunderbolt code would call.
- Risks: state transitions are subtle and split across off/enable/change/rollback paths; some error recovery intentionally ignores failures; several operations depend on upstream/downstream directionality being correct. `tb_port_tmu_time_sync_disable()` passing `true` into `tb_port_tmu_time_sync()` is counterintuitive and worth tracing carefully.
- Study notes: read this as a state machine. The key distinction is initial enable from `OFF` versus mode change among already-enabled legacy modes, with enhanced uni-directional mode handled separately.

## `sources/bpf-next/drivers/thunderbolt/trace.h`
- Purpose: tracepoint definitions for raw Thunderbolt control traffic, including TX, RX, and event frames with lightweight packet decoding in `TP_printk`.
- Important symbols: `show_type_name()`, helper formatters `show_data_read_write()`, `show_data_error()`, `show_data_event()`, `show_route()`, `show_data()`, event class `tb_raw`, and concrete tracepoints `tb_tx`, `tb_event`, `tb_rx`.
- Dependencies: kernel tracing headers, `tb_msgs.h` packet layouts, and an external `tb_cfg_get_route()` helper for route decoding.
- Integration role: observability layer for control-channel debugging. It decodes known packet families enough to print route, addressing, errors, plug events, and raw dword payloads.
- Risks: helpers cast raw `u32 *` buffers directly to packed message structs, so incorrect `type`/`size` pairing can misformat output. The trace buffer stores `size / 4` dwords, assuming 32-bit alignment of payload sizes.
- Study notes: useful for correlating runtime control traffic with the message schemas in `tb_msgs.h`; ICM traffic is explicitly treated as host-router targeted with `route=0`.

## `sources/bpf-next/drivers/thunderbolt/tunnel.c`
- Purpose: core implementation of Thunderbolt tunnel discovery, allocation, activation, bandwidth management, and credit initialization for PCIe, DP, DMA, and USB3 tunnels.
- Important symbols: tunnel/path constants (`TB_PCI_HOPID`, `TB_DP_*`, `TB_DMA_CREDITS`, `TB_DPRX_TIMEOUT`), allocators/discovery APIs `tb_tunnel_alloc_*()` / `tb_tunnel_discover_*()`, lifecycle `tb_tunnel_activate()` / `tb_tunnel_deactivate()`, bandwidth methods, and many transport-specific helpers.
- Configuration/module parameters: `dprx_timeout`, `dma_credits`, and `bw_alloc_mode` are runtime tunables that directly affect DPRX polling, DMA credit reservation, and USB4 DP bandwidth allocation mode.
- Dependencies: Linux workqueues, kref/list/slab/time helpers, `"tunnel.h"`, `"tb.h"`, many hardware helpers (`tb_path_alloc/discover/activate`, `tb_*_port_enable`, `usb4_*` bandwidth/config routines, ACPI policy gates like `tb_acpi_may_tunnel_*()`).
- Integration role: this is the behavioral center of Thunderbolt data-path setup. It translates topology plus policy into concrete hop paths, hardware enablement, credit accounting, user-visible events, and optional dynamic bandwidth adjustment.
- Risks: large surface area with several protocol-specific state machines. DP is particularly complex: capability exchange, CM handshake, optional bandwidth-allocation mode, delayed DPRX completion, and async callback/refcount handling. DMA credit reservation mutates per-port accounting and must unwind cleanly on failure. Discovery paths intentionally tolerate partial tunnels before cleanup.
- Study notes: the file is easiest to follow by transport: PCIe/DP/DMA/USB3 each have a self-contained block with common tunnel lifecycle hooks. The KUnit file exercises many of these code paths and is a good companion when studying this implementation.

## `sources/bpf-next/drivers/thunderbolt/tunnel.h`
- Purpose: public interface and data model for Thunderbolt tunnels.
- Important symbols: `enum tb_tunnel_type`, `enum tb_tunnel_state`, `struct tb_tunnel`, discovery/allocation APIs, lifecycle APIs, bandwidth APIs, event enum `tb_tunnel_event`, and logging helpers `tb_tunnel_*`.
- Configuration/model details: `struct tb_tunnel` embeds type-specific hook pointers for activation, bandwidth calculation/allocation, teardown, and async DPRX callback state. `paths[]` is a flex-array annotated with `__counted_by(npaths)`.
- Dependencies: `"tb.h"` for core Thunderbolt types, Linux `kref`, workqueue, and list infrastructure through included definitions.
- Integration role: abstraction boundary between generic tunnel management and transport-specific implementations in `tunnel.c`. Callers operate mostly through this API and the function-pointer hooks hidden behind the struct.
- Risks: the struct mixes common state, async DP-specific state, and function hooks; misuse of state (`INACTIVE` vs `ACTIVATING` vs `ACTIVE`) can lead to wrong bandwidth semantics. Logging macros assume both endpoint ports are non-NULL and dereference them.
- Study notes: read this before `tunnel.c` to understand the contract: alloc/discover build the object, activate/deactivate drive hooks, and the bandwidth helpers are optional capabilities rather than guaranteed features.
