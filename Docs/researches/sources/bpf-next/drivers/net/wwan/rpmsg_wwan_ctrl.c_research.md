# Research: sources/bpf-next/drivers/net/wwan/rpmsg_wwan_ctrl.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol_ops.c`
- Purpose: implements the IOSM shared-memory IPC protocol data path and control path: message ring allocation/commit, UL/DL transfer descriptor lifecycle, pipe cleanup, and status queries.
- Important symbols: `ipc_protocol_free_msg_get()` reserves a message-ring slot; `ipc_protocol_msg_hp_update()` publishes the new head and rings `ipc_pm_signal_hpda_doorbell()`. Message builders are `ipc_protocol_msg_prepipe_open()`, `_close()`, `_prep_sleep()`, `_prep_feature_set()`, all dispatched by `ipc_protocol_msg_prep()`.
- Data movement: `ipc_protocol_ul_td_send()` fills UL TDs from an `sk_buff_head`; `ipc_protocol_ul_td_process()` validates completed UL TDs against `IPC_CB(skb)->mapping`; `ipc_protocol_dl_td_prepare()` allocates DMA-backed RX skbs; `ipc_protocol_dl_td_process()` validates DMA address/length/completion status and discards aborted/error buffers.
- Dependencies/integration: tightly coupled to `struct iosm_protocol`, shared-memory layout `p_ap_shm`, PCIe DMA helpers (`ipc_pcie_alloc_skb()`, `ipc_pcie_kfree_skb()`), per-pipe ring state in `struct ipc_pipe`, and completion tracking via `rsp_ring`.
- Risks/study notes: correctness depends on endian conversions and head/tail bookkeeping across firmware-owned shared memory; cleanup resets shared head/tail arrays unconditionally; UL/DL completion paths reject mismatched DMA addresses and oversize buffers, which is good for corruption detection but can drop traffic if firmware/driver ring state diverges.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol_ops.h`
- Purpose: declares the on-wire/on-shared-memory protocol types used by `iosm_ipc_protocol_ops.c`, including message formats, TD format, message prep API, and completion status enums.
- Important symbols/configuration: `SIZE_MASK`, `COMPLETION_STATUS`, `RESET_BIT`; message enums `ipc_mem_msg`, `ipc_mem_msg_cs`; TD completion enum `ipc_mem_td_cs`; dispatcher enum `ipc_msg_prep_type`; packed ABI structs like `struct ipc_mem_msg_open_pipe` and `struct ipc_protocol_td`.
- Dependencies/integration: this header is the ABI contract between AP driver code and modem firmware/shared memory, so field order, width, and `__packed` layout matter. External code consumes the exported helpers for prep/process/send/cleanup.
- Risks/study notes: the comments document semantic meaning of completion/status bits and sleep/reset behavior; any layout change would be firmware-visible. Study this first when reasoning about shared-memory compatibility.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_task_queue.c`
- Purpose: implements a tasklet-backed serialized task queue used to defer work from interrupt or callback context into tasklet context, with optional synchronous completion.
- Important symbols: `ipc_task_queue_handler()` drains the ring and invokes queued callbacks; `ipc_task_queue_add_task()` enqueues work under `q_lock`, uses `smp_wmb()`, and optionally waits on a stack `completion`; `ipc_task_queue_send_task()` optionally duplicates the message payload for async safety.
- Dependencies/integration: depends on `struct iosm_imem`, `struct ipc_task`, Linux tasklets, completions, and spinlocks. `ipc_task_init()` allocates/initializes the tasklet and lock; `ipc_task_deinit()` kills the tasklet and force-completes/frees queued items.
- Risks/study notes: queue overflow is handled by logging and failure; synchronous callers read the callback return value from the queue slot after completion; message ownership is subtle because `size > 0` causes `kmemdup()` and deferred free only when `is_copy` is set.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_task_queue.h`
- Purpose: defines the task queue data structures and the public queue/tasklet API.
- Important symbols/configuration: `IPC_THREAD_QUEUE_SIZE` is fixed at 256; `struct ipc_task_queue_args` carries callback, opaque message, size, integer arg, synchronous completion pointer, and returned `response`; `struct ipc_task` wraps `tasklet_struct` plus the ring buffer.
- Dependencies/integration: used by IMEM-side code to schedule serialized tasklet work with `ipc_task_queue_send_task()`.
- Risks/study notes: the bitfield `u8 is_copy:1` encodes ownership; queue indices are plain `unsigned int` positions into a fixed circular array.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_trace.c`
- Purpose: exposes modem trace data through `debugfs` and relayfs, and opens/closes a dedicated trace control channel on demand.
- Important symbols/configuration: relay sizing is fixed by `IOSM_TRC_SUB_BUFF_SIZE` and `IOSM_TRC_N_SUB_BUFF`; `ipc_trace_port_rx()` writes received trace payloads to the relay channel; `ipc_trace_ctrl_file_write()` toggles `TRACE_ENABLE`/`TRACE_DISABLE` by opening or closing the control port.
- Dependencies/integration: depends on `debugfs`, `relay`, IMEM channel helpers (`ipc_imem_sys_port_open/close`, `ipc_imem_channel_init`, `ipc_chnl_cfg_get`), and the parent device’s `debugfs_dir`.
- Risks/study notes: enable/disable is mutex-protected, but relay/debugfs creation return values are not validated here; trace receive path always frees the skb after relay write.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_trace.h`
- Purpose: declares the trace control object and the public trace helpers, with `CONFIG_WWAN_DEBUGFS` stubs when debugfs support is disabled.
- Important symbols: `enum trace_ctrl_mode`, `struct iosm_trace`, `ipc_is_trace_channel()`, `ipc_trace_init()`, `ipc_trace_deinit()`, `ipc_trace_port_rx()`.
- Dependencies/integration: includes `linux/debugfs.h`, `linux/relay.h`, and IOSM channel/IMEM headers. The stubbed `ipc_trace_port_rx()` drops skbs when debugfs is absent.
- Risks/study notes: compile-time feature gating changes behavior materially; code elsewhere can safely call the helpers unconditionally.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_uevent.c`
- Purpose: sends modem state notifications to userspace as asynchronous kernel uevents.
- Important symbols: `ipc_uevent_send()` allocates `struct ipc_uevent_info`, formats `IOSM_EVENT=<event>`, and schedules `ipc_uevent_work()`; worker emits `KOBJ_CHANGE` via `kobject_uevent_env()`.
- Dependencies/integration: uses generic kernel workqueues and the device’s `kobj`.
- Risks/study notes: allocation uses `GFP_ATOMIC`, so callers can invoke from atomic context; the event string must fit in `MAX_UEVENT_LEN`.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_uevent.h`
- Purpose: defines exported event names, max event length, the queued-work container, and the send API.
- Important symbols/configuration: fixed strings like `UEVENT_MDM_READY`, `UEVENT_CRASH`, `UEVENT_MDM_TIMEOUT`; `MAX_UEVENT_LEN` is 64.
- Dependencies/integration: consumers supply a `struct device *` and one of the event strings or another short event token.
- Risks/study notes: ABI to userspace is string-based, so event spelling is effectively externally visible.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_wwan.c`
- Purpose: bridges IOSM IPC channels to Linux WWAN netdevices, handling link create/open/stop/tx/rx and per-session flow control.
- Important symbols: `struct iosm_wwan` stores `sub_netlist[]` indexed by session/if_id; `ipc_wwan_link_open()` opens an IPC WWAN channel; `ipc_wwan_link_transmit()` hands skbs to `ipc_imem_sys_wwan_transmit()`; `ipc_wwan_receive()` maps first nibble to IPv4/IPv6 protocol and injects with `netif_rx()`.
- Dependencies/integration: uses WWAN core registration (`wwan_register_ops()`), per-link `wwan_netdev_drvpriv()`, IOSM IMEM WWAN open/close/transmit helpers, and RCU to protect `sub_netlist`.
- Risks/study notes: `dss` parameter is present but unused in the visible RX function; bounds checks enforce valid session IDs; error paths free skbs and update drop stats manually.

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_wwan.h`
- Purpose: declares WWAN init/deinit/RX/flow-control entry points for the IOSM WWAN layer.
- Important symbols: `ipc_wwan_init()`, `ipc_wwan_deinit()`, `ipc_wwan_receive()`, `ipc_wwan_tx_flowctrl()`.
- Dependencies/integration: thin public surface over the implementation in `iosm_ipc_wwan.c`.
- Risks/study notes: `ipc_wwan_receive()` documents DSS vs IP interface IDs, but that distinction is not consumed in the visible implementation.

## `sources/bpf-next/drivers/net/wwan/mhi_wwan_ctrl.c`
- Purpose: generic MHI-based WWAN control-port driver that exposes MHI channels such as AT/QMI/MBIM/NMEA as WWAN ports.
- Important symbols: `struct mhi_wwan_dev` tracks port, MHI device, RX budget, and refill work; `mhi_wwan_ctrl_start()` prepares transfer and seeds RX buffers; `mhi_wwan_ctrl_tx()` queues TX and applies `wwan_port_txoff()` on full queues; `mhi_ul_xfer_cb()` and `mhi_dl_xfer_cb()` complete UL/DL transfers.
- Dependencies/integration: depends on MHI core queueing APIs, WWAN port APIs, workqueues, skb destructor callbacks, and the channel ID table `mhi_wwan_ctrl_match_table`.
- Risks/study notes: RX buffer budget is intentionally coupled to skb lifetime via `__mhi_skb_destructor()` to avoid unbounded allocations; start/stop must coordinate `MHI_WWAN_RX_REFILL` under `rx_lock`.

## `sources/bpf-next/drivers/net/wwan/mhi_wwan_mbim.c`
- Purpose: implements MBIM-over-MHI network data transport, including MBIM NTB/NDP framing on TX and MBIM de-aggregation/session dispatch on RX.
- Important symbols/configuration: `MHI_DEFAULT_MRU`, `MHI_MBIM_DEFAULT_MTU`, `struct mhi_mbim_context`, `struct mhi_mbim_link`; `mbim_tx_fixup()` prepends MBIM headers; `mhi_mbim_rx()` parses NTH16/NDP16 and dispatches per session; `mhi_net_skb_agg()` chains overflow fragments across MHI transfers.
- Dependencies/integration: uses MHI data channels, WWAN link ops, USB CDC NCM/MBIM structure definitions, RCU-protected per-session hash lists, delayed RX refill work, and netdevice stats via `u64_stats_sync`.
- Risks/study notes: RX validation is extensive but still trusts in-skb offsets after bounds checks; session handling mixes `if_id` and `session` values in hashing/list lookup, worth reading carefully when tracing mux IDs; aggregated fragment handling relies on `frag_list` chaining and exact overflow semantics from MHI.

## `sources/bpf-next/drivers/net/wwan/qcom_bam_dmux.c`
- Purpose: Qualcomm BAM-DMUX raw-IP WWAN network driver using DMAEngine plus SMEM state lines for remote power-control handshake.
- Important symbols/configuration: `BAM_DMUX_NUM_CH`, `BAM_DMUX_NUM_SKB`, `struct bam_dmux`, per-packet `struct bam_dmux_hdr`; TX path queues DMA-mapped skbs and uses runtime PM wakeup work for deferred TX; RX path parses DMUX commands `DATA/OPEN/CLOSE` and dynamically registers per-channel netdevices.
- Dependencies/integration: integrates DMAEngine, runtime PM, Qualcomm SMEM state bits (`pc`/`pc-ack`), platform IRQs, and raw-IP netdevices. `bam_dmux_runtime_resume()` is the key power-state handshake with the remote side.
- Risks/study notes: correctness is power-state-heavy; deferred TX uses a bitmask of pending ring entries, so slot reuse timing matters; RX accepts unknown non-IP payloads as `ETH_P_MAP`; channel open can create netdevices lazily from workqueue context.

## `sources/bpf-next/drivers/net/wwan/t7xx/Makefile`
- Purpose: build manifest for the MediaTek T7xx WWAN driver aggregation object.
- Important symbols/configuration: `obj-${CONFIG_MTK_T7XX} := mtk_t7xx.o`; `mtk_t7xx-y` lists PCIe, state, control-message, WWAN, CLDMA, DPMAIF, and netdev object files; `t7xx_port_trace.o` is added only under `CONFIG_WWAN_DEBUGFS`.
- Dependencies/integration: shows that CLDMA and DPMAIF are both part of the same composite driver, with trace support optional.
- Risks/study notes: useful map for subsystem boundaries; this subset only covers part of the listed source set.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_cldma.c`
- Purpose: low-level CLDMA register programming helpers for the T7xx modem control path.
- Important symbols/configuration: register access helpers such as `t7xx_cldma_hw_init()`, `_restore()`, `_start_queue()`, `_resume_queue()`, `_stop_all_qs()`, `_irq_en/_irq_dis_*()`, `_tx_done()`, `_rx_done()`, and `_clear_ip_busy()`. Address mode is selected via `enum t7xx_hw_mode`.
- Dependencies/integration: pure MMIO layer used by higher-level CLDMA HIF code; relies on register definitions from `t7xx_cldma.h` and 64-bit non-atomic IO helpers.
- Risks/study notes: this file is hardware-contract code; ordering and exact register choice differ between AO/PDN bases and TX vs RX. Study together with the header to understand queue control and interrupt masking semantics.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_cldma.h`
- Purpose: declares CLDMA register map, bit definitions, queue counts, hardware mode enum, and the low-level CLDMA API.
- Important symbols/configuration: queue counts `CLDMA_TXQ_NUM`/`CLDMA_RXQ_NUM`, interrupt bit masks, physical base addresses, register offsets, reset bits, `struct t7xx_cldma_hw`, and function prototypes for start/stop/status/IRQ helpers.
- Dependencies/integration: consumed by both the register helper layer and the higher-level CLDMA HIF implementation.
- Risks/study notes: this is the authoritative visible hardware map for CLDMA in this subset; changing constants would directly affect MMIO behavior.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_dpmaif.c`
- Purpose: low-level DPMAIF hardware programming for the T7xx data path: interrupt setup, UL/DL queue configuration, BAT/PIT initialization, start/stop, and interrupt decoding.
- Important symbols/configuration: `t7xx_dpmaif_hw_init()` sequences reset, SRAM init, interrupt setup, queue property programming, DL BAT/frag/PIT config, UL DRB config, and init-done signaling. `t7xx_dpmaif_hw_get_intr_cnt()` decodes TX/DL interrupt status into `dpmaif_hw_intr_st_para`.
- Dependencies/integration: tightly coupled to register definitions in `t7xx_reg.h` and public types in `t7xx_dpmaif.h`; higher-level DPMAIF HIF code uses this as its hardware backend.
- Risks/study notes: many flows poll `*_NOT_READY` bits with timeouts; interrupt handling deliberately masks queue-done interrupts before scheduling bottom halves; DL queue setup assumes queue 0 owns shared BAT/frag tables.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_dpmaif.h`
- Purpose: public DPMAIF hardware-facing definitions: queue counts, timeout constants, queue state structs, init parameters, interrupt enums, and exported hardware helper prototypes.
- Important symbols/configuration: `struct dpmaif_hw_info`, `struct dpmaif_hw_params`, `enum dpmaif_hw_intr_type`, RX queue IDs `DPF_RX_QNO0/1`, and hardware sizing constants like `DPMAIF_HW_BAT_PKTBUF`, `DPMAIF_HW_MTU_SIZE`.
- Dependencies/integration: shared between low-level DPMAIF register code and higher-level HIF TX/RX control code.
- Risks/study notes: interrupt enum values and array sizing in `struct dpmaif_hw_intr_st_para` define the contract for ISR decoding; queue-count constants drive ring allocation sizes elsewhere.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_cldma.c`
- Purpose: higher-level CLDMA host interface implementation for T7xx control traffic, including descriptor-ring allocation, IRQ/workqueue handling, PM integration, TX send API, RX refill, and suspend/resume choreography.
- Important symbols: `struct cldma_queue` rings are built from `struct cldma_request`/`struct cldma_gpd`; `t7xx_cldma_late_init()` allocates DMA pools and TX/RX rings; `t7xx_cldma_send_skb()` is the main TX submission path; `t7xx_cldma_irq_work_cb()` dispatches CLDMA L2 interrupts into per-queue workqueues.
- Dependencies/integration: sits on top of `t7xx_cldma.c` MMIO helpers, T7xx PCIe PM APIs (`t7xx_pci_disable_sleep()`, PM entities), port-proxy RX callbacks, PCIe interrupt registration arrays, and workqueue-based bottom halves.
- Risks/study notes: heavy concurrency surface across `cldma_lock`, per-ring `ring_lock`, waitqueues, runtime PM, and modem sleep-disable completions. Queue start/resume logic handles powered-off hardware by reinitializing CLDMA start addresses on demand.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_cldma.h`
- Purpose: defines CLDMA HIF software data structures, ring/descriptor formats, queue/controller objects, buffer sizes, and exported lifecycle/send helpers.
- Important symbols/configuration: buffer sizes `CLDMA_JUMBO_BUFF_SZ`, `CLDMA_SHARED_Q_BUFF_SZ`, `CLDMA_DEDICATED_Q_BUFF_SZ`; `struct cldma_gpd`, `struct cldma_request`, `struct cldma_ring`, `struct cldma_queue`, `struct cldma_ctrl`; `enum cldma_id` and `enum cldma_cfg`.
- Dependencies/integration: consumed by the CLDMA HIF implementation and other T7xx modules that hold `struct cldma_ctrl *`.
- Risks/study notes: `CLDMA_Q_IDX_DUMP` plus dedicated/shared queue config hints at a special dump/exception path; `GPD_FLAGS_HWO` and `GPD_FLAGS_IOC` are key descriptor ownership bits.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif.c`
- Purpose: top-level DPMAIF host-interface orchestration for T7xx data traffic, wiring hardware init/stop, PCIe IRQ registration, software ring allocation, PM entities, and modem-state-driven start/stop.
- Important symbols: `t7xx_dpmaif_hif_init()` allocates `struct dpmaif_ctrl`, registers PM entity and PCIe IRQs, and allocates RX/TX software resources; `t7xx_dpmaif_start()` populates `dpmaif_hw_params`, allocates initial BAT/frag buffers, initializes HW, sends initial BAT counts, and enables IRQs; `t7xx_dpmaif_md_state_callback()` maps modem states to start/stop actions.
- Dependencies/integration: depends on low-level DPMAIF helpers, separate RX/TX helper modules, T7xx PCIe interrupt tables, PM entity registration, and a callback vtable back into the netdev layer.
- Risks/study notes: start/stop is stateful (`DPMAIF_STATE_PWROFF/PWRON`); visible error paths free shared BAT tables directly after partial start failures, so ownership/refcount behavior with per-RX-queue references deserves careful tracing.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif.h`
- Purpose: defines DPMAIF software control structures used above the raw hardware layer, including BAT bookkeeping, RX/TX queue state, ISR metadata, callback hooks, and exported helpers.
- Important symbols/configuration: `struct t7xx_skb_cb` stored in skb control buffer; `struct dpmaif_bat_request`, `struct dpmaif_rx_queue`, `struct dpmaif_tx_queue`, `struct dpmaif_ctrl`, `enum dpmaif_state`, `enum dpmaif_txq_state`, `struct dpmaif_callbacks`.
- Dependencies/integration: shared by DPMAIF core, RX, and TX modules plus the network layer that supplies `recv_skb`/`state_notify` callbacks.
- Risks/study notes: `bat_req`/`bat_frag` are shared resources with refcounting; RX queues carry NAPI state and sleep-lock coordination fields, showing that runtime PM and softirq processing are intertwined.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_rx.c`
- Purpose: implements T7xx DPMAIF RX-side software rings and NAPI processing: BAT/fragment allocation, PIT parsing, skb assembly, buffer recycling, and RX stop/clear behavior.
- Important symbols/configuration: fixed ring sizes `DPMAIF_BAT_COUNT`, `DPMAIF_FRG_COUNT`, `DPMAIF_PIT_COUNT`; `t7xx_dpmaif_rx_buf_alloc()` and `t7xx_dpmaif_rx_frag_alloc()` populate BAT/frag BAT; `t7xx_dpmaif_napi_rx_poll()` is the NAPI entry; PIT parsing is split across helpers like `t7xx_dpmaif_parse_msg_pit()`, `t7xx_dpmaif_get_rx_pkt()`, `t7xx_dpmaif_get_frag()`, and `t7xx_dpmaif_rx_start()`.
- Dependencies/integration: depends on DPMAIF hardware helpers for BAT/PIT indices, T7xx PCI sleep-disable handshake, NAPI/GRO, and callback delivery into `t7xx_netdev` via `dpmaif_ctrl->callbacks->recv_skb()`.
- Risks/study notes: RX correctness depends on PIT sequence checking and careful BAT bitmap release/add accounting; shared BAT tables are recycled asynchronously through `bat_release_work`; fragmented packet assembly uses page frags and skb frags, so buffer ownership and DMA unmap order are critical.
