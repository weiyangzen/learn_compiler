## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_pf.c`
- PF-side FM10K control plane: reset/init, queue and interrupt setup, GLORT/VLAN programming, PF<->switch mailbox messaging, and SR-IOV/VF resource management.
- Important symbols: `fm10k_reset_hw_pf`, `fm10k_init_hw_pf`, `fm10k_update_vlan_pf`, `fm10k_update_xc_addr_pf`, `fm10k_configure_dglort_map_pf`, `fm10k_iov_assign_resources_pf`, `fm10k_iov_reset_resources_pf`, `fm10k_update_hw_stats_pf`, and the final `mac_ops_pf` / `iov_ops_pf` vtables.
- Dependencies are mostly register/macro definitions from `fm10k_type.h`, TLV helpers from `fm10k_tlv.*`, VF message definitions from `fm10k_vf.h`, and generic helpers such as `fm10k_disable_queues_generic`, `fm10k_get_host_state_generic`, `fm10k_sm_mbx_init`.
- Integration role: this is the PF implementation backing `fm10k_pf_info`; higher layers bind through `fm10k_info.get_invariants`, then dispatch all PF hardware/IOV operations through the ops tables.
- Risks: heavy reliance on register ordering and mailbox side effects; VF init paths temporarily repurpose `TDBAL/TDBAH/TDLEN` to pass MAC/ITR metadata; `fm10k_update_vlan_pf` uses packed `vid/len` semantics and unsigned decrement/underflow termination that is correct-looking but easy to misread or break.
- Study notes: GLORT validity is checked by masking against `hw->mac.dglort_map`; PF stats use `TXQCTL(0)` as a reset canary; ARI support directly changes `total_vfs` from 7 to 64; many “enable/disable port” flows are split between hardware register state and switch API mailbox requests.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_pf.h`
- PF-facing protocol/ABI header for TLV mailbox messages and PF-specific data layouts.
- Important symbols: `enum fm10k_pf_tlv_msg_id_v1`, `enum fm10k_pf_tlv_attr_id_v1`, `struct fm10k_mac_update`, `struct fm10k_global_table_data`, `struct fm10k_swapi_error`, and the handler-construction macros such as `FM10K_PF_MSG_LPORT_MAP_HANDLER`.
- Dependencies: builds on `fm10k_type.h`, `fm10k_common.h`, and the generic TLV handler macro scheme from `fm10k_tlv.h`.
- Integration role: defines the wire-format constants shared by `fm10k_pf.c` mailbox producers/consumers and preserves alignment requirements for structures copied directly into TLV payloads.
- Risks: the packed/aligned structs are effectively ABI; field order, size, or alignment changes would break mailbox interoperability. The comments explicitly warn about 4-byte alignment.
- Study notes: the message ID space is partitioned by function (`XCAST`, MAC update, LPORT create/delete, PVID update, flow-table ops), which makes it a good index when tracing PF mailbox traffic.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_tlv.c`
- Generic TLV encoder/decoder for FM10K mailbox traffic, plus a built-in self-test message generator/parser.
- Important symbols: `fm10k_tlv_msg_init`, `fm10k_tlv_attr_put_*` / `get_*`, `fm10k_tlv_attr_parse`, `fm10k_tlv_msg_parse`, `fm10k_tlv_msg_error`, `fm10k_tlv_msg_test_create`, `fm10k_tlv_msg_test`.
- Dependencies: layout macros and type metadata from `fm10k_tlv.h`; endian helpers and Ethernet helpers via transitive includes.
- Integration role: all PF/VF mailbox code in this subset depends on this file for serialization, validation, and dispatch of typed message payloads.
- Risks: buffer sizing is caller-managed; put helpers append into `msg` without local capacity checks. `fm10k_tlv_attr_parse` silently ignores unknown-but-valid attributes, which is compatibility-friendly but can hide partial protocol mismatches.
- Study notes: attributes are validated against a sorted descriptor table; nested TLVs are supported via `fm10k_tlv_attr_nest_start/stop`; the test path is useful as executable documentation for every supported attribute kind.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_tlv.h`
- Declares the TLV wire format, attribute typing system, handler table shape, and convenience macros for encoding/decoding scalar types.
- Important symbols: header bitfield macros (`FM10K_TLV_*_SHIFT/MASK`), `FM10K_TLV_DWORD_LEN`, `FM10K_TLV_RESULTS_MAX`, `enum fm10k_tlv_type`, `struct fm10k_tlv_attr`, `struct fm10k_msg_data`.
- Dependencies: `fm10k_type.h` for integer/kernel types and forward declarations of `fm10k_hw` / mailbox structures.
- Integration role: this is the mailbox protocol foundation used by both PF and VF code; handler arrays in other files must match its expectations, especially sorted IDs and attribute descriptors.
- Risks: macros encode structural invariants into bit math; wrong length constants or unsorted handler/attribute arrays will cause parse failures or misdispatch. `FM10K_TLV_RESULTS_MAX` also caps attribute ID space observed by the parser.
- Study notes: the “message vs attribute” distinction is one flag bit in the common header; scalar put/get macros are thin wrappers over the generic value helpers, so signedness is protocol metadata rather than different storage logic.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_type.h`
- Core FM10K hardware/model header: device IDs, register map, bit masks, enums, queue/descriptor formats, stats structures, PF/VF ops tables, and the top-level `fm10k_hw`.
- Important symbols: register definitions (`FM10K_*`), `struct fm10k_hw`, `struct fm10k_mac_info`, `struct fm10k_iov_info`, `struct fm10k_vf_info`, `struct fm10k_mac_ops`, `struct fm10k_iov_ops`, descriptor layouts, and VF mode flag macros.
- Dependencies: Linux integer/ethernet types and mailbox definitions from `fm10k_mbx.h`.
- Integration role: all FM10K implementation files in this group consume this header as the authoritative hardware ABI and software object model.
- Risks: this is effectively the contract between driver logic and silicon; register constants, bitfields, and packed descriptor layouts are brittle. Several mechanisms are intentionally overloaded, notably `TDLEN` carrying VF ITR scale during bootstrap.
- Study notes: `fm10k_vf_info.mbx` must remain the first field because PF code casts mailbox pointers back to VF state; `FM10K_VF_FLAG_*` splits capability bits from enabled-mode bits; `fm10k_hw_stats` only allocates queue stats for PF-visible queues (`FM10K_MAX_QUEUES_PF`).

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_vf.c`
- VF-side FM10K implementation: stop/reset/init, mailbox-driven MAC/VLAN and port-state control, multicast/unicast requests, and VF stats/ops registration.
- Important symbols: `fm10k_stop_hw_vf`, `fm10k_reset_hw_vf`, `fm10k_init_hw_vf`, `fm10k_msg_mac_vlan_vf`, `fm10k_update_uc_addr_vf`, `fm10k_update_mc_addr_vf`, `fm10k_update_lport_state_vf`, `fm10k_update_xcast_mode_vf`, and `fm10k_vf_info`.
- Dependencies: register/structure macros from `fm10k_type.h`, VF message IDs/attrs from `fm10k_vf.h`, TLV helpers from `fm10k_tlv.*`, and generic helpers such as `fm10k_stop_hw_generic`, `fm10k_disable_queues_generic`, `fm10k_pfvf_mbx_init`.
- Integration role: complements `fm10k_pf.c`; the VF mostly requests policy changes over mailbox, while the PF enforces them and pushes bootstrap data back through special registers and messages.
- Risks: VF queue discovery depends on reading inverted register values to detect ownership and resource count; MAC/VLAN changes are constrained by PF-provided permanent MAC and VLAN override policy; `configure_dglort_map_vf` is an explicit stub.
- Study notes: VF initialization learns `default_vid` from `TXQCTL(0)` and `itr_scale` from overloaded `TDLEN(0)`; port readiness is represented by `hw->mac.dglort_map` being changed from `NONE` to `ZERO`.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_vf.h`
- VF mailbox protocol header: message IDs, attribute IDs for MAC/VLAN and lport state, and handler macro wrappers.
- Important symbols: `enum fm10k_vf_tlv_msg_id`, `enum fm10k_tlv_mac_vlan_attr_id`, `enum fm10k_tlv_lport_state_attr_id`, `FM10K_VF_MSG_*_HANDLER`, and `fm10k_vf_info`.
- Dependencies: `fm10k_type.h`, `fm10k_common.h`, and the generic TLV handler machinery.
- Integration role: defines the VF<->PF mailbox ABI consumed by `fm10k_vf.c` and PF-side VF message handlers in `fm10k_pf.c`.
- Risks: attribute numbering must stay consistent with handler result indexing; a mismatch here would silently corrupt message interpretation.
- Study notes: VF message space is small and focused: MSI-X rescan, MAC/VLAN operations, and lport state transitions.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/Makefile`
- Kbuild manifest for the Intel `i40e` driver.
- Important configuration: `ccflags-y` and `subdir-ccflags-y` add `-I$(src)`; `obj-$(CONFIG_I40E) += i40e.o`; `i40e-y` lists core compilation units; `i40e-$(CONFIG_I40E_DCB)` conditionally adds DCB support.
- Dependencies: kernel Kbuild variables and config symbols, especially `CONFIG_I40E` and `CONFIG_I40E_DCB`.
- Integration role: defines the driver binary composition; useful for knowing that `i40e_adminq.c` and headers in this group are part of the base object, while DCB files are optional.
- Risks: build inclusion is config-sensitive, so code paths guarded only by header declarations may compile differently depending on `CONFIG_I40E_DCB`.
- Study notes: this file is the fastest way to see the major architectural slices of the i40e driver: adminq, common/hmc/nvm, txrx, PTP, virtchnl PF, XSK, devlink.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e.h`
- Large umbrella header for the i40e PF driver: feature flags, state enums, major runtime structures (`i40e_pf`, `i40e_vsi`, `i40e_veb`, filters, channels), helper inlines, and public function prototypes.
- Important symbols: queue/ring sizing macros, `enum i40e_state`, `enum i40e_pf_flags`, `struct i40e_pf`, `struct i40e_vsi`, `struct i40e_q_vector`, filter structs, and helper inlines like `i40e_info_nvm_ver`, `i40e_netdev_to_pf`, `i40e_pf_for_each_vsi`, `i40e_get_max_num_descriptors`.
- Dependencies: broad kernel networking headers plus i40e internal headers (`i40e_dcb.h`, `i40e_io.h`, `i40e_register.h`, `i40e_txrx.h`, etc.).
- Integration role: central type-definition hub for most of the i40e driver. `i40e_adminq.c` uses `struct i40e_hw` members defined through this header chain; many other C files depend on these object models and helper APIs.
- Risks: very high coupling; structure layout and flag semantics are shared across many compilation units. Inline helpers embed policy, such as NVM version formatting based on `eetrack`.
- Study notes: `i40e_pf` aggregates nearly all subsystem state, including AdminQ, SR-IOV, PTP, filters, VSI/VEB topology, and reset tracking; iterator macros and small inline helpers are worth learning because they encode common traversal patterns.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_adminq.c`
- Implements Admin Queue allocation, register programming, initialization/shutdown, send/receive path mechanics, and firmware capability bootstrap for i40e.
- Important symbols: `i40e_init_adminq`, `i40e_shutdown_adminq`, `i40e_asq_send_command_atomic_exec`, `i40e_clean_arq_element`, `i40e_set_hw_caps`, plus the ASQ/ARQ ring alloc/free/config helpers.
- Dependencies: memory allocators from `i40e_alloc.h`, register access macros from `i40e_register.h`, AQ commands/prototypes from `i40e_prototype.h`, and `struct i40e_adminq_info` from `i40e_adminq.h`.
- Integration role: this is the transport layer for firmware/AdminQ communication. Driver startup depends on it to learn FW/API/NVM versions, set capability bits, and later issue AQ commands safely under mutex protection.
- Risks: concurrency and hardware state are tightly coupled. Queue indices, tail updates, and timeout loops must stay exact; async/postponed command rules are validated but still subtle. Error mapping often collapses FW failures to generic `-EIO`.
- Study notes: ASQ completion uses head-pointer progress instead of DD bits; ARQ buffers are pre-posted DMA buffers recycled in place; `i40e_init_adminq` retries firmware-version fetch after resume to handle early-FW readiness races.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_adminq.h`
- Declares the i40e Admin Queue ring/data structures, descriptor helpers, send-command detail metadata, ARQ event wrapper, and AQ error-to-POSIX conversion.
- Important symbols: `struct i40e_adminq_ring`, `struct i40e_asq_cmd_details`, `struct i40e_arq_event_info`, `struct i40e_adminq_info`, `I40E_ADMINQ_DESC`, `I40E_ADMINQ_DETAILS`, `i40e_aq_rc_to_posix`, `I40E_ASQ_CMD_TIMEOUT`.
- Dependencies: Linux mutexes, DMA/virtual memory helpers from `i40e_alloc.h`, and AQ descriptor definitions from `i40e_adminq_cmd.h`.
- Integration role: shared contract for `i40e_adminq.c` and any caller issuing AQ commands or consuming AQ events.
- Risks: queue/ring fields are assumed by macro indexing and low-level code; misuse of `callback`, `async`, `postpone`, or `wb_desc` in `i40e_asq_cmd_details` can easily create completion-order bugs.
- Study notes: `i40e_aq_rc_to_posix` is a local translation table for FW return codes, useful when tracing how firmware-specific errors surface to kernel callers.
