## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_cmd.h`
- Purpose: command-queue ABI header for PF-side HNS3 hardware/firmware interaction. It defines command payload layouts, bitfields, register offsets, and `hclge_cmd_send()` entrypoint used by the rest of the driver.
- Important symbols: `hclge_cmd_setup_basic_desc()` wraps common descriptor init; `HCLGE_TQP_*`, `HCLGE_CFG_*`, `HCLGE_MAC_*`, VLAN/PFC/FD/TSO/GRO/reset/FEC/SFP constants define wire-format bit positions; many `struct ..._cmd` types map 24-byte command payloads exactly.
- ABI sensitivity: pervasive `__le16/__le32/__le64`, packed layout (`#pragma pack(1)` for `hclge_mac_ethertype_idx_rd_cmd`), fixed-size reserved fields, and descriptor-chaining expectations make this header binary-interface critical.
- Dependencies: Linux endian/types/MMIO headers, `hnae3.h`, and `hclge_comm_cmd.h`; consumers in DCB, debugfs, error handling, TM, VLAN, MAC, FD, and reset flows cast `desc.data` to these structs.
- Integration role: this is the shared schema layer tying higher-level policy code to firmware opcodes and device registers; most PF control paths depend on these definitions to encode/decode commands correctly.
- Risks: bitfield misuse, wrong descriptor count for multi-BD commands, packed struct alignment assumptions, and silent firmware/driver drift if layouts change without synchronized opcode support.
- Study notes: group the file mentally by subsystem: queue/interrupt setup, buffer/TM/DCB, MAC/link/FEC, VLAN/filtering, queue control/reset, loopback/LED, flow director, diagnostics, device specs, PHY/WoL.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_dcb.c`
- Purpose: implements PF Data Center Bridging control hooks for IEEE ETS/PFC/DSCP app mappings and mqprio offload.
- Important symbols: `hclge_ieee_ets_to_tm_info()` and `hclge_tm_info_to_ieee_ets()` translate between kernel DCB state and internal TM state; `hclge_ets_validate()`/`hclge_ets_sch_mode_validate()` enforce supported TSA modes and 100% ETS bandwidth sum; `hclge_setup_tc()` handles mqprio channel-mode reconfiguration.
- Dependencies: `hclge_main.h`, `hclge_dcb.h`, `hclge_tm.h`, `hnae3.h`, plus many TM/client helpers such as `hclge_tm_schd_setup_hw()`, `hclge_pause_setup_hw()`, `hclge_buffer_alloc()`, `hclge_notify_client()`, `hclge_dscp_to_tc_map()`.
- Integration role: bridges user-visible netlink/DCB operations into full hardware reprogramming sequences, including client down/uninit, TM flush, queue mapping update, RSS reinit, and client init/up.
- Risks: configuration changes are disruptive and rely on multi-step rollback; `hclge_ieee_setets()` and `hclge_setup_tc()` temporarily tear down NIC clients, so partial failures can leave state divergent between software and hardware. DSCP app updates also require careful rollback of `dcb_ieee_setapp/delapp`.
- Validation behavior: rejects unsupported TSA values, zero ETS bandwidth, non-contiguous mqprio queue offsets, non-power-of-two queue counts, tx rate settings, and TC counts above device or allocated TQP limits.
- Study notes: follow three state machines separately: IEEE ETS/PFC, DSCP-to-TC mapping, and mqprio. The repeated `notify down -> flush -> reprogram -> init/up` pattern is the core operational model.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_dcb.h`
- Purpose: tiny feature gate for DCB support.
- Important symbols: `hclge_dcb_ops_set()` is declared only when `CONFIG_HNS3_DCB` is enabled; otherwise a no-op inline stub preserves call sites.
- Dependencies: includes `hclge_main.h` for `struct hclge_dev`.
- Integration role: lets the broader driver call DCB setup unconditionally while keeping builds valid when DCB is disabled.
- Risks: minimal; behavior difference is compile-time only.
- Study notes: this file exists to isolate `CONFIG_HNS3_DCB` from the rest of the PF code.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_debugfs.c`
- Purpose: large debugfs/seqfile implementation exposing hardware state, TM/DCB/QoS configuration, register dumps, VLAN/loopback/PTP info, MAC tables, FD state, reset/service info, and various diagnostic command outputs.
- Important symbols: `hclge_dbg_cmd_send()` is the reusable multi-BD debug command helper; `hclge_dbg_reg_info[]` maps debug command enums to firmware opcodes and register metadata; `hclge_dbg_cmd_func[]` maps user-facing debug commands to seqfile dump functions.
- Dependencies: `hclge_debugfs.h`, `hclge_err.h`, `hclge_main.h`, `hclge_regs.h`, `hclge_tm.h`, `hnae3.h`, plus many command structs from `hclge_cmd.h`. It uses TM query helpers, PTP query helpers, VLAN command helpers, and device capability tests.
- Integration role: this is the observability surface for PF internals. It decodes firmware command replies into human-readable debugfs output rather than changing configuration.
- Data model: many static `hclge_dbg_dfx_message` tables define label-to-register-index mappings for BIOS/SSU/IGU/RPU/NCSI/RTC/PPP/RCB/TQP diagnostics; dump functions either print a single descriptor set or iterate over queues/TCs/VFs/rules.
- Risks: heavy dependence on exact descriptor sizing and per-command BD counts; several dumps allocate descriptor arrays from firmware-reported counts, so bogus counts or firmware mismatches would be dangerous. Output paths also read mutable state under varying lock coverage; e.g. MAC list and FD rule walks do lock, but many other dumps assume stable hardware/driver state.
- Study notes: the file naturally splits into four areas: generic DFX register dumping, TM/DCB/QoS introspection, object/state dumps (MAC/UMV/VLAN/PTP/loopback), and command-dispatch registration. `hclge_dbg_get_read_func()` is the final lookup entrypoint.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_debugfs.h`
- Purpose: supporting types/constants for the debugfs implementation.
- Important symbols: management-table bit masks (`HCLGE_DBG_MNG_*`), DFX BD-number offsets (`HCLGE_DBG_DFX_*_OFFSET`), helper structs such as `hclge_qos_pri_map_cmd`, `hclge_dbg_bitmap_cmd`, `hclge_dbg_reg_type_info`, `hclge_dbg_func`, `hclge_dbg_vlan_cfg`.
- Dependencies: includes `linux/etherdevice.h` and `hclge_cmd.h`; uses `enum hnae3_dbg_cmd`, `enum hclge_opcode_type`, `read_func`, and `struct hclge_dev` from included headers.
- Integration role: shared schema/header for `hclge_debugfs.c`, especially for typed interpretation of descriptor payloads and command dispatch records.
- Risks: bitfields in `hclge_qos_pri_map_cmd` and `hclge_dbg_bitmap_cmd` are compact but can be compiler-layout sensitive conceptually; in this code they are used against firmware payload bytes, so any portability change would matter.
- Study notes: this header is intentionally lightweight; most operational logic lives in `hclge_debugfs.c`.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_devlink.c`
- Purpose: devlink integration for reporting firmware versions and supporting driver reinit reload.
- Important symbols: `hclge_devlink_info_get()` publishes generic FW version and, on newer hardware, SCC firmware version via `hclge_devlink_scc_info_get()`; `hclge_devlink_reload_down()`/`_up()` map `DEVLINK_RELOAD_ACTION_DRIVER_REINIT` onto NIC client reset notifications.
- Dependencies: kernel `devlink` API plus `hclge_devlink.h`; uses `hclge_query_scc_version()`, firmware version bit extraction macros from `hnae3`, NIC client ops, and RTNL locking.
- Integration role: connects HNS3 PF lifecycle to standard devlink management surfaces. Reload is implemented as client down/uninit and init/up, not full PCI reset.
- Risks: reload path refuses operation if reset handling is already active, but otherwise assumes `nic_client` and its `reset_notify` callbacks are present and consistent. Unsupported reload actions return `-EOPNOTSUPP`.
- Study notes: the file is small; the main design choice is using the existing client notification model instead of bespoke reload logic.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_devlink.h`
- Purpose: header for devlink glue.
- Important symbols: `HCLGE_DEVLINK_FW_SCC_LEN`, `struct hclge_devlink_priv { struct hclge_dev *hdev; }`, and init/uninit prototypes.
- Dependencies: `hclge_main.h`.
- Integration role: defines the `devlink_priv()` payload used by `hclge_devlink.c`.
- Risks: minimal; just shared declarations.
- Study notes: this is a thin companion header, not a policy file.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_err.c`
- Purpose: central hardware error handling and logging for NIC and RoCE blocks, including interrupt enable/disable, RAS/MSI-X error query/clear flows, reset escalation, per-module register dumps, and VF-specific queue fault recovery.
- Important symbols: many static `hclge_hw_error[]` tables map status bits to log strings and reset levels; `hclge_config_nic_hw_error()` enables/disables block interrupt reporting; `hclge_handle_hw_ras_error()` and `hclge_handle_hw_msix_error()` are the main runtime handlers; `hclge_handle_error_info_log()` parses aggregate firmware-provided error logs.
- Dependencies: `hclge_err.h`, debugfs helper `hclge_dbg_cmd_send()`, command helpers from the common command layer, many device capability/version checks, reset/VF helpers (`hclge_inform_reset_assert_to_vf`, `hclge_inform_vf_reset`, `hclge_reset_tqp`), and kernel timing/FIFO utilities.
- Integration role: this file is the PF’s fault-management core. It converts raw hardware status into logs plus `ae_dev->hw_err_reset_req` bit requests, which higher-level recovery logic can act on.
- Design pattern: query status BD counts first, allocate descriptor arrays sized by firmware, query status, decode via table-driven mappings, request resets, then clear hardware state. Separate paths exist for HNS RAS, HNS MSI-X, RoCEE RAS, MAC tunnel interrupts, and firmware-provided consolidated error records.
- Risks: very stateful and hardware-version-sensitive. A wrong mask, descriptor index, or clear opcode can either miss serious faults or clear evidence prematurely. Several handlers continue after partial failures, so recovery semantics depend on accumulated reset bits and later orchestration.
- VF fault handling: `hclge_handle_vf_queue_err_ras()` can isolate VF-caused queue errors using a returned bitmap and trigger per-VF recovery instead of PF/global reset when supported.
- Study notes: read in layers: first interrupt configuration functions, then RAS/MSI-X query/clear handlers, then consolidated error-log parsing, then VF-fault recovery. The static error tables are the semantic map for nearly all later logic.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_err.h`
- Purpose: declarations and constants for the PF error-handling subsystem.
- Important symbols: register addresses/masks (`HCLGE_RAS_PF_OTHER_INT_STS_REG`, `HCLGE_*_INT_EN*`, `HCLGE_*_MASK`), BD-count minima, error/module/type enums, and metadata structs (`hclge_hw_blk`, `hclge_hw_error`, `hclge_sum_err_info`, `hclge_type_reg_err_info`, `hclge_mod_reg_common_msg`).
- Dependencies: `hclge_main.h`, `hclge_debugfs.h`, `hnae3.h`.
- Integration role: provides the hardware-facing constants and typed containers consumed by `hclge_err.c` for interrupt programming, firmware log parsing, and module register dumping.
- ABI/config sensitivity: several constants encode exact firmware command reply layouts and register-bit meanings; `HCLGE_REG_NUM_MAX`, BD counts, and descriptor sizing assumptions are foundational to safe parsing.
- Risks: stale masks or enum IDs would corrupt error interpretation or reset escalation decisions. The file also mixes NIC and RoCEE domains, so version/capability guards in callers matter.
- Study notes: treat this as the vocabulary file for `hclge_err.c`: bit masks define what is queried/enabled, enums define how parsed errors are labeled, and structs define the in-memory format of aggregate error records.
