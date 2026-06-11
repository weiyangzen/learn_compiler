## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_hw.c`
- Purpose: low-level hardware access layer for QED PF/VF functions. It manages PTT window allocation/programming, register read/write helpers, bulk BAR copies, PXP pretend operations, DMAE command construction/execution, and generic HW error notification.
- Important symbols: `struct qed_ptt`, `struct qed_ptt_pool`, `qed_ptt_pool_alloc/free`, `qed_ptt_acquire_context`, `qed_ptt_set_win`, `qed_wr`, `qed_rd`, `qed_memcpy_{from,to}`, pretend helpers (`qed_fid_pretend`, `qed_port_pretend`, `qed_port_fid_pretend`), DMAE helpers (`qed_dmae_opcode`, `qed_dmae_execute_command`, `qed_dmae_host2grc`, `qed_dmae_grc2host`, `qed_dmae_host2host`), `qed_hw_err_notify`, `qed_dmae_sanity`.
- Configuration/constants: timeout policy for PTT acquisition differs for atomic vs sleepable paths; PTT window addresses derive from `PXP_*` register layout; DMAE completion waits poll `DMAE_COMPLETION_VAL` with `DMAE_MIN_WAIT_TIME`; channel is tied to `rel_pf_id`.
- Dependencies: heavy use of register macros and hardware layouts from `qed_hsi.h`, `qed_reg_addr.h`, `qed.h`; coherent DMA APIs for DMAE command/completion/intermediate buffers; callers need a valid `qed_hwfn`, often a reserved or acquired `qed_ptt`.
- Integration role: this is the core substrate used by init, interrupt, tunnel, queue-manager, and protocol code. Higher layers mostly program hardware by going through `qed_wr`/`qed_rd`/DMAE rather than touching BAR mappings directly.
- Risks: `qed_memcpy_hw()` assumes dword-granular transfers and silently truncates any non-4-byte tail; PTT acquisition spins/sleeps until timeout, so leaks or unreleased PTTs can stall unrelated flows; DMAE wait uses polling and can report success during recovery by design; several paths write packed structs directly via casts/endian conversions, so layout drift would be dangerous.
- Study notes: trace the flow `qed_wr/qed_rd -> qed_set_ptt -> qed_ptt_set_win`; then study DMAE as `opcode setup -> command buffer write -> GO register -> completion polling`. Pretend support is PXP-specific context switching for register access, not a generic software indirection.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_hw.h`
- Purpose: public declarations and constants for the low-level HW/PTT/DMAE interface exposed by `qed_hw.c`.
- Important symbols: `enum reserved_ptts`, DMAE command enums/constants, PTT accessors, memcpy helpers, pretend helpers, `qed_vfid_to_concrete`, `qed_dmae_info_alloc/free`, `union qed_qm_pq_params`, `qed_init_fw_data`, `qed_dmae_sanity`, `qed_hw_err_notify`.
- Configuration/constants: `DMAE_CMD_SIZE`, `DMAE_CMD_SIZE_TO_FILL`, `DMAE_MAX_CLIENTS`, `QED_HW_ERR_MAX_STR_SIZE`. These values shape command-buffer layout and error-reporting behavior across the driver.
- Dependencies: includes `qed.h` and `qed_dev_api.h`, so prototypes depend on core driver types like `qed_hwfn`, `qed_dev`, and `enum qed_hw_err_type`.
- Integration role: boundary header between core hardware access and higher-level subsystems such as firmware init, interrupts, and protocol offload code.
- Risks: comments and actual behavior diverge in a few places (`qed_rd` comment says “Return: Void”); consumers must respect required contexts even when the header does not express them, especially for sleepability and PTT ownership.
- Study notes: this file is best read as the contract for `qed_hw.c`; pair each declaration with its implementation to understand expected call patterns and lifetime rules.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_init_fw_funcs.c`
- Purpose: builds runtime-init register values and direct hardware programming for queue manager, rate limiting, WFQ, tunnel parsing, GFT filtering, context validation, overlay buffer setup, and firmware string helpers.
- Important symbols: QM sizing/macros (`QM_PQ_MEM_4KB`, `QM_RL_INC_VAL`, `QM_GLOBAL_RL_UPPER_BOUND`), runtime init helpers (`qed_qm_common_rt_init`, `qed_qm_pf_rt_init`, `qed_tx_pq_map_rt_init`, `qed_other_pq_map_rt_init`, `qed_pf_wfq_rt_init`, `qed_vport_rl_rt_init`), stop-command path (`qed_send_qm_stop_cmd`), tunnel/GFT programming helpers, overlay allocation/init/free helpers, `qed_get_protocol_type_str`, `qed_get_ramrod_cmd_id_str`.
- Configuration/constants: many hardware policy defaults live here, including 100Gbps max link speed, RL/WFQ bounds, PBF pure loopback line budget, BTB jumbo/headroom assumptions, and command queue layout.
- Dependencies: uses runtime-init storage macros from `qed_init_ops.h`, direct register access via `qed_wr/qed_rd`, offsets from `qed_iro_hsi.h` and `qed_reg_addr.h`, and many HSI structs/bitfields.
- Integration role: translates driver resource allocation and PF/vport parameters into the runtime arrays and selective immediate GRC writes consumed during HW bring-up and feature configuration.
- Risks: resource math is dense and hardware-specific; bad inputs often return `-1` after partial runtime population; several algorithms assume symmetric TCs and fixed jumbo-frame sizing; `qed_dmae_to_grc()` mutates the caller buffer endian order temporarily on fallback path.
- Study notes: split reading into three themes: QM memory/topology programming, feature toggles (VXLAN/GENEVE/GRE/GFT), and overlay/RDMA assert support. The QM code is mostly “compute register image, store with `STORE_RT_REG`.”

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_init_ops.c`
- Purpose: executes firmware-provided initialization scripts and runtime arrays, including decompression/pattern expansion, conditional phase/mode handling, DMAE-assisted wide-bus writes, polling commands, and initial GTT/firmware-data setup.
- Important symbols: `pxp_global_win`, `iro_arr`, `qed_init_iro_array`, `qed_init_store_rt_reg`, `qed_init_rt`, `qed_init_alloc/free`, `qed_init_cmd_wr`, `qed_init_cmd_rd`, `qed_init_cmd_cb`, `qed_init_cmd_mode_match`, `qed_init_run`, `qed_gtt_init`, `qed_init_fw_data`.
- Configuration/constants: `QED_INIT_MAX_POLL_COUNT`, `QED_INIT_POLL_PERIOD_US`; DMAE is disabled during `PHASE_ENGINE` until the `DMAE_READY_CB` callback passes sanity; runtime array bounds are guarded by `RUNTIME_ARRAY_SIZE`.
- Dependencies: depends on firmware binary layout types/macros from `qed_hsi.h`; uses `qed_dmae_host2grc`, `qed_wr`, `qed_rd`; requires parsed `cdev->fw_data`.
- Integration role: this is the firmware-init interpreter for the device. Higher-level setup code prepares runtime values, then `qed_init_run()` replays init ops into hardware in phase/mode-aware order.
- Risks: runtime valid bits are cleared as init progresses, so repeated calls without repopulating runtime state can behave differently; the mode-expression evaluator is recursive and trusts firmware tree correctness; wide-bus writes hard-fail if DMAE is required but unavailable.
- Study notes: the critical path is `qed_init_fw_data()` parsing the firmware blob, then `qed_init_run()` iterating `init_ops`. The file is mostly an interpreter for encoded init commands, not hand-authored register policy.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_init_ops.h`
- Purpose: declarations/macros for the init-ops runtime infrastructure.
- Important symbols: `qed_init_iro_array`, `qed_init_run`, `qed_init_alloc/free`, `qed_init_store_rt_reg`, `qed_init_store_rt_agg`, `STORE_RT_REG`, `OVERWRITE_RT_REG`, `STORE_RT_REG_AGG`, `qed_gtt_init`.
- Configuration/constants: no major policy constants; most value comes from store macros that abstract runtime-array staging.
- Dependencies: includes `qed.h`; relies on core types and runtime-array storage inside `qed_hwfn`.
- Integration role: shared header between init-op executor and feature-specific code that populates runtime values, especially `qed_init_fw_funcs.c` and interrupt setup code.
- Risks: `OVERWRITE_RT_REG` is just an alias of `STORE_RT_REG`, so there is no semantic protection against accidental overrides.
- Study notes: treat this as the small API surface for “write intended init value now, flush later during init sequence.”

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_int.c`
- Purpose: interrupt, attention, IGU, CAU, status-block, and doorbell-recovery implementation for the driver.
- Important symbols: status-block wrappers (`struct qed_pi_info`, `struct qed_sb_sp_info`, `struct qed_sb_attn_info`), attention descriptors (`struct aeu_invert_reg_bit`, `aeu_descs`), specific attention callbacks (`qed_mcp_attn_cb`, `qed_pswhst_attn_cb`, `qed_grc_attn_cb`, `qed_pglueb_rbc_attn_cb`, `qed_dorq_attn_cb`), DPC path `qed_int_sp_dpc`, status-block lifecycle (`qed_int_sb_init/setup/release`, `qed_int_alloc/free/setup`), IGU/CAU helpers (`qed_int_cau_conf_sb`, `qed_int_igu_enable`, `qed_int_igu_reset_cam`, `qed_int_igu_read_cam`), doorbell recovery (`qed_db_rec_handler`).
- Configuration/constants: attention groups/regs (`MAX_ATTN_GRPS`, `NUM_ATTN_REGS`), polling timings for cleanup and doorbell recovery, default CAU coalescing usecs, and many bitfield definitions mirroring hardware attention registers.
- Dependencies: direct GRC access through `qed_rd/qed_wr`; IGU/CAU/DORQ/MISC register maps from `qed_reg_addr.h`; debug attention parsing through `qed_dbg_*`; SR-IOV/VF helpers; slowpath IRQ registration and MCP event handling.
- Integration role: central runtime interrupt engine. It binds IRQ delivery to per-protocol callbacks, translates raw AEU bits into actionable diagnostics, maintains IGU SB ownership, and performs recovery for dropped/overflowed doorbells.
- Risks: attention handling is highly stateful (`known_attn`, parity masks, deassertion-only callbacks) and easy to misunderstand; many fatal paths mask future attentions permanently; `qed_dorq_attn_handler()` has explicit missed-attention recovery, implying races are expected; IGU CAM reset mutates hardware allocation state and is sensitive to PF/VF resource accounting.
- Study notes: read in layers: status-block/DPC path first, then attention assertion/deassertion logic, then IGU/CAU provisioning. The long `aeu_descs` tables encode most of the semantic mapping from raw hardware bits to driver behavior.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_int.h`
- Purpose: public interrupt/IGU/CAU/status-block interface and register-field definitions used outside `qed_int.c`.
- Important symbols: IGU PF/VF config bit defines, `enum igu_ctrl_cmd`, `struct igu_ctrl_reg`, `enum qed_coalescing_fsm`, status-block APIs, IGU discovery/reset APIs, callback registration APIs, `struct qed_igu_block`, `struct qed_igu_info`, `QED_SP_SB_ID`, `QED_SB_INVALID_IDX`, `QED_MAPPING_MEMORY_SIZE`.
- Configuration/constants: coalescing defaults and timer-res defaults, status flags for IGU block ownership (`FREE`, `VALID`, `PF`, `DSB`).
- Dependencies: includes `qed.h`; uses types such as `struct cau_sb_entry`, `struct qed_sb_info`, and `enum qed_int_mode`.
- Integration role: interface contract for protocols and core bring-up code to allocate SBs, register slowpath completions, inspect debug state, and configure interrupt delivery.
- Risks: several APIs assume PF-only semantics but expose no compile-time restriction; caller must know when hardware is initialized versus runtime-array phase.
- Study notes: pair this header with `qed_int.c` to understand which APIs are safe during init versus live operation.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iro_hsi.h`
- Purpose: generated-style offset accessors for firmware/storm internal RAM objects (“IRO” layout), turning indexed offset metadata into typed register/RAM address macros.
- Important symbols: the enum of IRO entries and the large set of `*_OFFSET(...)` / `*_SIZE` macros for T/M/U/X/Y/P storm stats, queue producers, overlay buffer addresses, RDMA assert levels, LL2 stats, and protocol-specific structures.
- Configuration/constants: `E4_IRO_ARR_OFFSET` selects the per-chip starting point inside the backing IRO array.
- Dependencies: assumes a visible `IRO` table/array of descriptors with `base`, `size`, `m1`, `m2` fields; those values are installed from `qed_init_ops.c` via `iro_arr`.
- Integration role: shared ABI layer between driver C code and firmware memory layout. Files like `qed_iscsi.c` use these macros to compute BAR0 RAM offsets safely.
- Risks: this header is pure macro arithmetic, so any mismatch between enum order and `iro_arr` contents is catastrophic but silent; there is at least one apparent typo-like macro name (`MSTORM_QUEUE_STAT_SIZ`) that consumers must use carefully.
- Study notes: do not read it as logic; read it as address-generation metadata. Cross-reference enum positions with `iro_arr` population in `qed_init_ops.c`.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iscsi.c`
- Purpose: iSCSI offload implementation, covering function start/stop ramrods, connection acquire/offload/update/terminate flows, connection object caching, stats retrieval, and export of the public `qed_iscsi_ops`.
- Important symbols: `struct qed_iscsi_conn`, async callback `qed_iscsi_async_event`, ramrod builders (`qed_sp_iscsi_func_start`, `qed_sp_iscsi_conn_offload`, `qed_sp_iscsi_conn_update`, `qed_sp_iscsi_conn_terminate`, `qed_sp_iscsi_mac_update`, `qed_sp_iscsi_func_stop`), connection lifecycle (`qed_iscsi_allocate_connection`, `qed_iscsi_acquire_connection`, `qed_iscsi_release_connection`, `qed_iscsi_free_connection`), stats helpers reading storm RAM via IRO offsets, exported ops table `qed_iscsi_ops_pass`.
- Configuration/constants: queue sizing comes from `pf_params.iscsi_pf_params`; the code assumes offload flags like `offl_flags = 0x1` during `qed_iscsi_offload_conn`; DBQ/BDQ addresses are derived from hardware resource starts.
- Dependencies: SPQ/ramrod infrastructure, context/CID allocation, chain allocator, LL2 ops, iSCSI HSI structs, IRO offset macros, interrupt SB numbering (`qed_get_igu_sb_id`), and hardware stats reads via `qed_memcpy_from`.
- Integration role: protocol glue between the generic QED core and consumers of `linux/qed/qed_iscsi_if.h`. It owns software connection objects and converts user-facing offload/update requests into firmware ramrods.
- Risks: connection lookup uses a hash keyed by `icid`; lifecycle correctness depends on callers releasing all connections before `stop`; `qed_iscsi_change_mac()` ignores its `mac` argument and posts a MAC update using the existing stored connection state, which looks suspicious; many fields are copied directly from caller-provided params with minimal validation.
- Study notes: follow the public ops table bottom-up. The main execution path is `start -> acquire_conn -> offload_conn/update/destroy -> release_conn -> stop`. Stats collection is separate and reads per-storm counters directly from BAR0 RAM.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iscsi.h`
- Purpose: iSCSI subsystem declarations and compile-time stubs when `CONFIG_QED_ISCSI` is disabled.
- Important symbols: `struct qed_iscsi_info`, `qed_iscsi_alloc/setup/free`, `qed_get_protocol_stats_iscsi`, and the disabled-config inline stubs.
- Configuration/constants: behavior is gated by `IS_ENABLED(CONFIG_QED_ISCSI)`.
- Dependencies: includes `tcp_common`, `qed_iscsi_if`, `qed_chain`, `qed_mcp`, `qed_sp`, and core `qed` headers; the struct stores callback context and a free-list lock for connection reuse.
- Integration role: small public surface used by core driver bring-up/teardown and MCP stats collection, while hiding the larger implementation in `qed_iscsi.c`.
- Risks: disabled-config stubs return `-EINVAL` or no-op, so callers must tolerate feature absence cleanly.
- Study notes: this header mainly documents ownership of `qed_iscsi_info`; all interesting behavior lives in `qed_iscsi.c`.
