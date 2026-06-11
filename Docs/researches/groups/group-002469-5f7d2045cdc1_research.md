## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_cmdq.c`
- **Purpose:** Implements the HiNIC command queue transport used to send control/management work queue elements (WQEs) to device firmware/microcode and receive completion events through CEQ.
- **Key flow:** `hinic_init_cmdqs()` allocates DMA pool + command WQs, writes queue context via `hinic_msg_to_mgmt()`, registers `cmdq_ceq_handler()`, and programs queue depth. `hinic_cmdq_direct_resp()` is the exported synchronous command path. `hinic_free_cmdqs()` unwinds all resources.
- **Important symbols/config:** Fixed queue geometry (`CMDQ_WQEBB_SIZE`, `CMDQ_DEPTH`, `CMDQ_WQ_PAGE_SIZE`), timeout (`CMDQ_TIMEOUT`), doorbell offseting (`CMDQ_DB_OFF`, `CMDQ_DB_ADDR()`), saved ARM bit tagging (`HINIC_SAVED_DATA_*`), and completion/data format enums.
- **Synchronization/model:** Submission side serializes producer index + doorbell writes with `cmdq_lock`; sync commands park per-slot `completion *` and `errcode *` arrays indexed by producer index; barriers (`wmb`, `dma_rmb`, `smp_rmb`) enforce HW-visible ordering.
- **Dependencies:** Relies on WQ helpers (`hinic_get_wqe`, `hinic_put_wqe`, `hinic_read_wqe`), CEQ registration from `hinic_hw_eqs`, HW interface and mgmt messaging, and WQE/header definitions from `hinic_hw_wqe.h`.
- **Integration role:** This is the control-plane bridge used later by `hinic_hw_io.c` to program SQ/RQ contexts and by init code to arm queues and configure HW queue depth.
- **Risks:** Heavily assumes only one command queue type is present today (`HINIC_MAX_CMDQ_TYPES == 1`); error-handling paths and some cleanup logic would need auditing if more types are added. Endianness handling for direct response uses `cpu_to_be64()` on readback, which works on LE but is semantically confusing. Timeout cleanup races are handled defensively, but slot reuse correctness depends on CEQ ordering.
- **Study notes:** Trace `cmdq_set_lcmd_wqe()` / `cmdq_set_direct_wqe()` first, then `cmdq_sync_cmd_direct_resp()`, then `cmdq_ceq_handler()` to understand request/completion lifecycle.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_cmdq.h`
- **Purpose:** Public definitions for command queue layout, queue context encoding, buffer sizes, and exported command queue APIs.
- **Important symbols/config:** Bitfield helpers for command queue context pages/blocks, saved ARM metadata, and doorbell layout; `HINIC_CMDQ_BUF_SIZE` and `HINIC_CMDQ_MAX_DATA_SIZE` constrain command payload size.
- **Core types:** `struct hinic_cmdq_buf` wraps DMA-able command buffers; `struct hinic_cmdq_ctxt` is the FW-programmed queue context; `struct hinic_cmdq` stores runtime queue state including completion/error pointer tables; `struct hinic_cmdqs` groups pool, WQ backing, and queue instances.
- **Dependencies:** Includes `hinic_hw_if.h` and `hinic_hw_wq.h`; enum values such as `enum hinic_mod_type` are consumed by higher-level code sending device commands.
- **Integration role:** Shared ABI-ish contract between command queue implementation, mailbox validation (`hinic_hw_mbox.c` checks VF-provided cmdq context), and IO initialization.
- **Risks/study notes:** `done` and `errcode` are stored as arrays of pointers rather than embedded objects, so lifetime/slot ownership is critical. Single queue type is encoded in `enum hinic_cmdq_type`, but APIs are written as if more may exist later.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_csr.h`
- **Purpose:** Central register-offset map for the device CSR space: function attributes, DMA attributes, PPF election, API-CMD chains, MSI-X, and AEQ/CEQ MMIO locations.
- **Important symbols/config:** Base/stride macros like `HINIC_CSR_API_CMD_*`, `HINIC_CSR_MSIX_*`, `HINIC_CSR_AEQ_*`, and `HINIC_CSR_CEQ_*` define the MMIO contract used throughout the driver.
- **Dependencies/integration:** Consumed by `hinic_hw_if.c` for basic HW state, `hinic_hw_eqs.c` for EQ page/control programming, and mailbox/API command code for CSR mailbox/API-CMD offsets.
- **Risks:** Pure macro file, so mistakes propagate silently; most offsets are hard-coded and effectively form the hardware ABI.
- **Study notes:** This file is best read alongside the bitfield helpers in `hinic_hw_if.h` and `hinic_hw_eqs.h`.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_dev.c`
- **Purpose:** Top-level device lifecycle orchestration: initialize HW interface, MSI-X, AEQs, PF/VF management plumbing, firmware context, IO resources, and expose helper operations.
- **Key flow:** `hinic_init_hwdev()` performs HWIF init -> MSI-X enable -> AEQ init -> PF/MGMT/mailbox init -> L2 reset -> capability fetch -> VF func init -> FW ctxt init -> resource activation. `hinic_free_hwdev()` tears that down in reverse.
- **Important symbols/config:** IRQ budgeting via `MAX_IRQS`, timeouts for outbound/DB readiness, and capability parsing in `parse_capability()` that derives usable queue-pair counts from HWIF-reported resources.
- **Dependencies:** Depends on almost every subsystem here: HWIF, EQs, mgmt channel, mailbox, IO/QP layer, VF support, and devlink fault reporting.
- **Integration role:** This is the subsystem root object builder. `hinic_hwdev_ifup()` later creates CEQs/QPs and programs IO context; `hinic_hwdev_ifdown()` clears IO resources and destroys QPs.
- **Risks:** Several flows “warn and force enable” outbound/DB state instead of failing immediately, so misconfigured hardware may limp forward. `parse_capability()` mixes FW capability values with locally available IRQ counts; queue count behavior is policy, not just raw FW state.
- **Study notes:** Read `hinic_init_hwdev()` and `hinic_hwdev_ifup()` together; they separate “device brought alive” from “IO datapath created”.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_dev.h`
- **Purpose:** Declares the main device object model, firmware command payload structs, command enums, fault-report schemas, and exported device-level APIs.
- **Important symbols/config:** `HINIC_MAX_QPS`, large `enum hinic_port_cmd`, `enum hinic_comm_cmd` consumers, reset/resource state enums, and ABI structs like `hinic_cmd_hw_ioctxt`, `hinic_msix_config`, `hinic_comm_board_info`, and fault/watchdog records.
- **Core types:** `struct hinic_hwdev` is the shared device root; `struct hinic_pfhwdev` extends it with PF-to-mgmt channel, NIC event callback table, and self-command dispatch info.
- **Dependencies:** Pulls in HWIF/EQ/QP/IO/mailbox headers and Linux devlink types.
- **Integration role:** This header is the control-plane schema hub used by init code, IO code, mailbox forwarding, and devlink health reporters.
- **Risks/study notes:** Many structs are clearly firmware message ABI and must stay layout-stable. The command enums are sparse and reused across mgmt/mailbox paths, so mismatches are hard to debug.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_eqs.c`
- **Purpose:** Implements asynchronous event queues (AEQs) and completion event queues (CEQs): DMA page allocation, MMIO register programming, IRQ/tasklet/workqueue dispatch, and callback registration.
- **Key flow:** `hinic_aeqs_init()` / `hinic_ceqs_init()` call `init_eq()`, which clears producer/consumer registers, programs EQ control registers, allocates coherent pages, initializes element wrap bits, sets MSI-X attributes, and requests IRQs. `remove_eq()` reverses that.
- **Important symbols/config:** Queue element access macros, hardware element sizes (`HINIC_AEQE_SIZE`, `HINIC_CEQE_SIZE`), default queue lengths, EQ page size, CEQ type extraction, and consumer-index checksum logic in `eq_update_ci()`.
- **Concurrency model:** AEQs defer handling to a singlethread workqueue; CEQs use tasklets. Callback registration uses enabled/running state bits and `cmpxchg` to prevent unregister races.
- **Dependencies:** Uses CSR offsets, HWIF register access, MSI-X attribute helpers, and device/mgmt subsystems via registered callbacks.
- **Integration role:** AEQs deliver mailbox/mgmt events; CEQs deliver command queue completions and possibly other completion-type notifications.
- **Risks:** Callback dispatch is single-consumer and logs “Unhandled” when no callback is registered; missed registration is fatal to functionality. VF CEQ control programming is special-cased through management firmware, highlighting direct-CSR privilege differences.
- **Study notes:** `eq_update_ci()` is central: understanding its wrap bit and checksum explains how software acknowledges consumed EQ entries.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_eqs.h`
- **Purpose:** Defines EQ register bitfields, event/queue enums, queue element structs, EQ runtime structures, and public init/register/free APIs.
- **Important symbols/config:** Bitfield helpers for AEQ/CEQ control and consumer index registers; limits `HINIC_MAX_AEQS`, `HINIC_MAX_CEQS`; event IDs like `HINIC_MBX_FROM_FUNC`, `HINIC_MSG_FROM_MGMT_CPU`, `HINIC_CEQ_CMDQ`.
- **Core types:** `struct hinic_eq` carries MMIO-facing state, queue geometry, DMA page arrays, IRQ naming, and deferred execution objects. `struct hinic_aeqs` and `struct hinic_ceqs` add callback tables.
- **Dependencies/integration:** Shared by EQ implementation, mailbox, mgmt, and command queue code for event IDs and callback APIs.
- **Risks/study notes:** `struct hinic_ceq_cb.ceqe_state` is typed as enum but treated as a bitmask state field. Event numbering is hardware ABI and must match CEQE/AEQE decoding.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_if.c`
- **Purpose:** Brings up the low-level PCI hardware interface: BAR mapping, hardware readiness polling, CSR attribute discovery, PPF election, DMA attribute programming, and MSI-X register access.
- **Key flow:** `hinic_init_hwif()` maps config/intr BARs, waits for management/PF readiness, reads function attributes, optionally elects PPF, then initializes default DMA attributes. `hinic_free_hwif()` unmaps BARs.
- **Important symbols/config:** `WAIT_HWIF_READY_TIMEOUT`, default PCIe DMA attribute programming, PF action setters, outbound/doorbell state accessors, and MSI-X vector masking via direct table writes.
- **Dependencies:** Uses CSR offsets from `hinic_hw_csr.h` and bitfield helpers/macros from `hinic_hw_if.h`.
- **Integration role:** This is the substrate every other subsystem uses for register IO and function identity (`func_idx`, PF idx, IRQ counts, AEQ/CEQ counts).
- **Risks:** Readiness polling is time-based and only logs self-test data on failure. PPF election is a read-modify-write on shared hardware state and assumes simple ownership semantics.
- **Study notes:** Start with `read_hwif_attr()` plus the accessor macros in the header to understand how the rest of the driver derives topology and resource counts.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_if.h`
- **Purpose:** Declares hardware-interface bitfields, function-type/resource macros, BAR constants, MMIO helper inlines, and exported low-level control APIs.
- **Important symbols/config:** Function attribute decoders (`HINIC_FA*`), MSI-X attribute encoders, BAR IDs, default EQ MSI-X tuning, and topology helpers like `HINIC_HWIF_NUM_AEQS()` / `HINIC_IS_VF()`.
- **Core types:** `struct hinic_func_attr` stores discovered hardware identity/capacity; `struct hinic_hwif` owns mapped BARs and parsed attributes.
- **Integration role:** This header is the low-level ABI lens for virtually all other files. The inline read/write helpers centralize endian conversion for CSR access.
- **Risks/study notes:** Endianness is intentionally inverted through `readl`/`writel` wrappers because device registers are big-endian formatted. The function-type mask is only 1 bit while enum has PF/VF/PPF values, implying encoding is more nuanced elsewhere; worth checking against hardware docs if behavior is odd.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_io.c`
- **Purpose:** Builds the IO datapath scaffold: CEQs, generic WQ pools, doorbell-area allocation, command queues, per-QP SQ/RQ objects, and firmware queue-context programming.
- **Key flow:** `hinic_io_init()` initializes CEQs, allocates WQ resources, maps the doorbell BAR, reserves DB pages for command queues, programs WQ page size, and initializes CMDQs. `hinic_io_create_qps()` then allocates per-QP WQs/DB/CI memory, creates SQ/RQ objects, writes SQ/RQ contexts through CMDQ, and cleans offload contexts.
- **Important symbols/config:** Doorbell geometry (`HINIC_DB_PAGE_SIZE`, `HINIC_DB_SIZE`), page-size policy (`HINIC_DEFAULT_WQ_PAGE_SIZE` vs `HINIC_HW_WQ_PAGE_SIZE`), DB free-list bookkeeping, and IO command IDs for queue-context modify/clean.
- **Dependencies:** Uses EQs, WQs, QP context builders, command queue transport, and mgmt messaging.
- **Integration role:** Connects abstract device init to concrete transmit/receive queue provisioning; it is the layer that turns resource counts into usable SQ/RQ arrays.
- **Risks:** Doorbell area allocator is a custom ring over page indices guarded by a semaphore; correctness depends on strict get/return pairing. Context programming is split into SQ and RQ writes, so partial success cases rely on teardown. VF vs PF page-size reset logic differs.
- **Study notes:** Follow `hinic_io_init()` first, then `hinic_io_create_qps()`, then `write_sq_ctxts()` / `write_rq_ctxts()` to see how FW-visible queue state is formed.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_io.h`
- **Purpose:** Declares IO-layer constants, doorbell allocator structures, the `hinic_func_to_io` aggregate, and exported IO init/QP APIs.
- **Important symbols/config:** Doorbell/page-size constants, `enum hinic_db_type`, `enum hinic_io_path`, and the `hinic_nic_cfg` mutex-protected configuration cache.
- **Core types:** `struct hinic_func_to_io` is the main datapath container: CEQs, WQ allocator, SQ/RQ WQ arrays, QPs, doorbell mapping, command queue area, CI memory, VF state, and NIC config state.
- **Dependencies/integration:** Sits between device-level code (`hinic_hw_dev.c`) and queue-level code (`hinic_hw_qp.c`, CMDQ layer).
- **Risks/study notes:** This structure is large and lifetime-sensitive; many members are only valid after specific init stages. The command queue DB area array is sized by `HINIC_MAX_CMDQ_TYPES`, reinforcing the current single-command-queue assumption.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mbox.c`
- **Purpose:** Implements function-to-function mailbox transport, primarily PF<->VF messaging, with segmentation, AEQ delivery, write-back completion, callback dispatch, and VF command validation.
- **Key flow:** `hinic_func_to_func_init()` allocates per-function receive state, write-back DMA status, workqueue, and AEQ callbacks. Sending goes through `hinic_mbox_to_func()` -> `send_mbox_to_func()` -> per-segment `send_mbox_seg()`. Receiving is reconstructed in `recv_mbox_handler()`, then dispatched asynchronously.
- **Important symbols/config:** Mailbox header bitfields, 48-byte segment size, 2040-byte payload limit, completion timeouts, message-id rollover, per-function mailbox arrays sized by `HINIC_MAX_FUNCTIONS`, and callback state bits.
- **Security/validation role:** PF-side `comm_pf_mbox_handler()` only forwards a whitelist of COMM commands from VFs; helpers like `check_cmdq_ctxt()`, `check_hwctxt()`, and `check_set_wq_page_size()` enforce structural constraints before relaying to mgmt.
- **Dependencies:** Uses AEQ callbacks, HWIF register access, mgmt messaging for PF forwarding and VF random-ID setup, and command-queue/IO context headers for validation.
- **Integration role:** This is the control path used when a VF cannot speak directly to management firmware; PF acts as validator/forwarder.
- **Risks:** Large persistent per-function buffers (`mbox_send` and `mbox_resp` arrays for 512 functions) are memory-heavy. Sequence handling is manual and drops invalid streams quietly after logging. The random-ID anti-spoof mechanism is only active when firmware supports it.
- **Study notes:** Read receive path in order: `hinic_mbox_func_aeqe_handler()` -> `recv_mbox_handler()` -> `recv_func_mbox_handler()`. Then inspect PF whitelist validation near `hw_cmd_support_vf`.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mbox.h`
- **Purpose:** Public mailbox protocol constants, callback types, runtime state structs, and exported APIs for PF/VF mailbox messaging.
- **Important symbols/config:** Mailbox error codes, CSR mailbox offsets, function-count limits, ack types, event states, and callback state bit positions.
- **Core types:** `struct hinic_recv_mbox`, `struct hinic_send_mbox`, and `struct hinic_mbox_func_to_func` hold message reconstruction state, send write-back state, callback tables, workqueue, and VF random-ID tracking.
- **Dependencies/integration:** Shared by mailbox implementation and higher layers that register PF/VF mailbox handlers or send mailbox RPCs.
- **Risks/study notes:** The callback state arrays are raw bitfields with busy-wait unregister logic. `MAX_FUNCTION_NUM` duplicates `HINIC_MAX_FUNCTIONS`, suggesting legacy naming carried forward.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mgmt.c`
- **Purpose:** Implements PF-to-management-CPU messaging over API-CMD, including synchronous request/response handling, async callback dispatch, segmentation handling, and VF fallback through mailbox.
- **Key flow:** `hinic_pf_to_mgmt_init()` allocates message buffers, initializes API-CMD chains, creates a workqueue, and registers AEQ callback `mgmt_msg_aeqe_handler()`. `hinic_msg_to_mgmt()` chooses direct mgmt RPC for PF/PPF or VF mailbox proxying for VFs.
- **Important symbols/config:** Sync message ID rollover, max message length (`MAX_MSG_LEN`), segment length (`SEGMENT_LEN`), per-command timeout overrides for set-func-state and firmware update, and message header encoding macros from the header.
- **Concurrency/model:** A semaphore serializes synchronous message buffer use. Response completion uses `recv_done`; incoming mgmt-originated requests are copied into heap work items and processed on a singlethread workqueue.
- **Dependencies:** Requires AEQ delivery, API-CMD chains, mailbox fallback, HWIF identity, and devlink health reporters.
- **Integration role:** Central RPC layer for almost every firmware-facing operation in the driver: capability fetch, queue/context setup, board info, resets, interrupt config, etc.
- **Risks:** Only synchronous mgmt messages are supported by the public API here; unsupported type logs an error. Response matching assumes a single in-flight sync request via shared `sync_msg_buf`. Buffer sizing is fixed at 2048 bytes.
- **Study notes:** The most useful path is `hinic_msg_to_mgmt()` -> `msg_to_mgmt_sync()` -> `send_msg_to_mgmt()` for outbound, then `mgmt_msg_aeqe_handler()` -> `recv_mgmt_msg_handler()` for inbound.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mgmt.h`
- **Purpose:** Declares management-message header encoding, mgmt command enums, callback state, PF-to-mgmt runtime structures, and exported mgmt APIs.
- **Important symbols/config:** Header bitfield macros, `enum hinic_comm_cmd` values used across command queue and mailbox forwarding, and `struct hinic_pf_to_mgmt` which owns the sync lock, buffers, recv state, API-CMD chains, and callback table.
- **Dependencies/integration:** Shared by mgmt implementation, device init, mailbox forwarding, and any subsystem issuing firmware RPCs.
- **Risks/study notes:** Command values in `enum hinic_comm_cmd` are part of a firmware ABI surface. `struct hinic_recv_msg` is reused for both requests and responses, so message ownership and completion timing matter.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_qp.c`
- **Purpose:** Implements queue-pair runtime mechanics: SQ/RQ context construction, queue object initialization/cleanup, WQE preparation/read/write helpers, doorbell formatting, and receive-completion handling.
- **Key flow:** `hinic_init_sq()` / `hinic_init_rq()` attach WQs and IRQ/MSI-X metadata, allocate saved-SKB arrays, RQ CQEs, and PI DMA memory. Context builders `hinic_sq_prepare_ctxt()` / `hinic_rq_prepare_ctxt()` serialize WQ physical layout and producer/consumer state into firmware format.
- **Important symbols/config:** SQ/RQ page sizes and depths, RX buffer size index mapping, prefetch thresholds, doorbell layout (`SQ_DB_OFF`, `HINIC_SQ_DB_INFO_*`), and WQE size helpers.
- **Dependencies:** Uses common WQE definitions, WQ allocator APIs, SGE helpers, and IO-layer page-size/db-area setup.
- **Integration role:** This is the low-level datapath queue abstraction consumed by the actual netdev transmit/receive logic elsewhere, and by `hinic_hw_io.c` for FW context programming.
- **Risks:** RQ completion readiness depends on per-slot coherent CQEs and manual `RXDONE` clearing; missed ordering would break receive recycling. SQ/RQ saved-SKB arrays are vmalloc-backed and indexed by masked queue position, so queue wrap semantics matter.
- **Study notes:** Understand the split between “prepare WQE in CPU format”, “convert to big-endian”, and “write to WQ/doorbell”. For receive, pair `hinic_rq_prepare_wqe()` with `hinic_rq_read_wqe()` / `hinic_rq_put_wqe()`.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_qp.h`
- **Purpose:** Declares QP/SQ/RQ runtime structs, queue size constants, offload helper APIs, and WQE/doorbell interfaces used by upper-layer Tx/Rx code.
- **Important symbols/config:** SQ doorbell field encoders, queue depth/page-size limits, RX buffer size enum/index mapping, and helpers for minimum TX WQE sizing.
- **Core types:** `struct hinic_sq`, `struct hinic_rq`, and `struct hinic_qp` encapsulate IRQ/MSI-X info, WQ backing, doorbell/CI pointers, saved skb arrays, CQE pointers, and debug hooks.
- **Dependencies/integration:** Shared by IO initialization and higher network datapath code that populates SQ/RQ WQEs.
- **Risks/study notes:** Buffer size constants are tied to firmware indices (`HINIC_RX_BUF_SZ_IDX` must track `HINIC_RX_BUF_SZ`). Struct fields like `dbg` are present but unused in this subset, so their lifecycle is outside the visible code.
