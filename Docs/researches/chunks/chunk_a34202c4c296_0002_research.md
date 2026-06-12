# Chunk Research: chunk_a34202c4c296_0002

Source path: `sources/linux/drivers/scsi/qla2xxx/qla_init.c`
Line range: 9695-10284

## Scope

This chunk covers the tail of the FCP priority helpers, dynamic multi-queue pair creation/deletion, small statistics helpers used by vendor BSG commands, and host port disable/enable entry points. It does not include the earlier FCP priority configuration loader/validator, the mailbox command implementation for setting priority, the queue creation internals, or the BSG request framing code.

## APIs and Entry Points

- `qla24xx_get_fcp_prio(scsi_qla_host_t *vha, fc_port_t *fcport)` is a static helper that searches `ha->fcp_prio_cfg` for the first valid priority entry matching the local/remote PID pair or WWPN pair. It returns the configured tag or `-1` if no match is available.
- `qla24xx_update_fcport_fcp_prio(scsi_qla_host_t *vha, fc_port_t *fcport)` is exported through `qla_gbl.h` and is invoked from login/discovery paths and FCP priority BSG handling. It applies a priority to a single logged-in target port.
- `qla24xx_update_all_fcp_prio(scsi_qla_host_t *vha)` iterates `vha->vp_fcports` and applies FCP priority to each port. It returns the result of the last update attempt, not an aggregate success/failure.
- `qla2xxx_create_qpair(struct scsi_qla_host *vha, int qos, int vp_idx, bool startqp)` allocates and wires a request/response queue pair for MQ/NVMe use.
- `qla2xxx_delete_qpair(struct scsi_qla_host *vha, struct qla_qpair *qpair)` tears down a previously created qpair and frees queue-pair-local memory and DMA DSD chain allocations.
- `qla2x00_count_set_bits(uint32_t num)` counts set bits using Kernighan's loop and is used to size statistics responses.
- `qla2x00_get_num_tgts(scsi_qla_host_t *vha)` counts `FCT_TARGET` entries in `vha->vp_fcports`.
- `qla2xxx_reset_stats`, `qla2xxx_start_stats`, and `qla2xxx_stop_stats` reset host/target counters requested by a flags mask.
- `qla2xxx_get_ini_stats` serializes host-level and per-target counters into a `ql_vnd_host_stats_resp` buffer.
- `qla2xxx_get_tgt_stats` fills one target statistics entry for a supplied `fc_rport`.
- `qla2xxx_disable_port` and `qla2xxx_enable_port` implement vendor-managed port isolation toggles used by BSG management commands.

## Control Flow

FCP priority matching is data-driven. `qla24xx_get_fcp_prio` first requires both a priority configuration pointer and `ha->flags.fcp_prio_enabled`. It walks `ha->fcp_prio_cfg->entry[]`, skips entries without `FCP_PRIO_ENTRY_VALID`, then independently checks source/destination PID fields and source/destination WWPN fields when their validity flags are set. A PID field equal to `INVALID_PORT_ID` and a WWPN equal to all ones are treated as wildcards. A match requires either both PID sides or both WWPN sides to match. If the matching entry has `FCP_PRIO_ENTRY_TAG_VALID`, its `tag` becomes the priority; otherwise the function still stops scanning and returns `-1`.

`qla24xx_update_fcport_fcp_prio` rejects non-target ports and ports without a valid loop ID before looking up a priority. On P3P hardware it only stores the low nibble into `fcport->fcp_prio`. On other hardware it sends the priority through `qla24xx_set_fcp_prio`; only a successful mailbox result updates the cached `fcport->fcp_prio` and logs a change message.

`qla24xx_update_all_fcp_prio` has a simple list traversal with no early exit. Because `ret` is overwritten on every port, a later failure can hide an earlier success and a later success can hide earlier failures.

`qla2xxx_create_qpair` is gated by firmware multi-queue capability (`fw_attributes & BIT_6`), MSI-X enablement, and the global module settings `ql2xmqsupport` or `ql2xnvmeenable`. The successful path allocates `struct qla_qpair`, initializes locks and lists, claims a qpair ID under `ha->mq_lock`, selects a free MSI-X vector, links the qpair into `vha->qp_list`, then creates the response queue before the request queue. After the queues are connected, it maps the qpair to a CPU if needed, enables DIF/DIX support when hardware and module settings allow it, creates an SRB mempool, creates a buffer pool sized from the request queue, marks the qpair online, and sets `vha->flags.qpairs_available`.

The qpair create failure path is label-based and unwinds in reverse order: buffer pool failure destroys the SRB mempool, mempool failure deletes the request queue, request queue failure deletes the response queue, response queue failure releases MSI-X/list/map/qpair ID state under `ha->mq_lock`, and all failures free the qpair object.

`qla2xxx_delete_qpair` marks `delete_in_progress`, frees the buffer pool, deletes request and response queues, releases any DMA DSD chain entries still linked on `qpair->dsd_list`, then removes the qpair from `queue_pair_map`, clears its ID bit, decrements `num_qpairs`, unlinks it from `vha->qp_list`, updates qpair availability flags when the list becomes empty, destroys the SRB mempool, and frees the qpair. If request or response queue deletion fails, it returns early after `qla_free_buf_pool`, leaving later qpair bookkeeping intact.

The statistics path splits response sizing from response filling. BSG code outside this chunk computes the required payload length using the same bit-count and target-count helpers before calling `qla2xxx_get_ini_stats`. Inside this chunk, `qla2xxx_get_ini_stats` writes entries in a fixed order for each requested initiator counter flag, then appends one target short-link-down entry per `FCT_TARGET` with an `rport` when `QLA2XX_TGT_SHT_LNK_DOWN` is requested. Reset/start/stop share the same reset implementation.

Port disable sets `ha->flags.port_isolated` first, checks PCI/register access and chip-down state, and if the VHA is online performs ISP abort cleanup and waits for session deletion. Port enable checks register access first, clears isolation, forces `vha->flags.online = 1`, sets `ISP_ABORT_NEEDED`, and wakes the DPC thread to reinitialize the adapter.

## State and Data Dependencies

- FCP priority depends on `ha->fcp_prio_cfg`, `ha->flags.fcp_prio_enabled`, `vha->d_id`, `vha->port_name`, `fcport->d_id`, `fcport->port_name`, `fcport->loop_id`, `fcport->port_type`, and `fcport->fcp_prio`.
- Qpair creation mutates `ha->num_qpairs`, `ha->qpair_qid_map`, `ha->queue_pair_map`, `qpair->id`, `qpair->vp_idx`, qpair list heads, qpair feature flags copied from `ha->base_qpair`, selected `qpair->msix->in_use`, `qpair->req`, `qpair->rsp`, `qpair->online`, `qpair->srb_mempool`, and `qpair->buf_pool`.
- Qpair deletion mutates the same maps/lists/flags and also drains `qpair->dsd_list` through `ha->dl_dma_pool`.
- Statistics use VHA counters (`hw_err_cnt`, `short_link_down_cnt`, `interface_err_cnt`, `cmd_timeout_cnt`, `reset_cmd_err_cnt`, `link_down_time`) and per-target counters (`tgt_short_link_down_cnt`, `tgt_link_down_time`) protected by `vha->hw->tgt.sess_lock` only for target-list counter reset and target-list stats reads.
- Port isolation is stored in `vha->hw->flags.port_isolated`; BSG dispatch outside this chunk uses that flag to deny most vendor commands while still permitting manage-port and host-stats commands.

## External Dependencies

- `qla24xx_set_fcp_prio` is implemented in `qla_mbx.c` and performs the firmware/mailbox operation for non-P3P priority updates.
- FCP priority configuration load, validation, enable/disable, and BSG command handling are outside this chunk in `qla_sup.c` and `qla_bsg.c`.
- `qla25xx_create_rsp_que`, `qla25xx_create_req_que`, `qla25xx_delete_rsp_que`, `qla25xx_delete_req_que`, `qla_create_buf_pool`, and `qla_free_buf_pool` are implemented in `qla_mid.c` and own queue ring allocation, firmware queue initialization, IRQ allocation/freeing, and buffer-pool memory.
- `qla_cpu_update` and `qla_83xx_start_iocbs` are inline helpers outside this chunk that set CPU affinity hints and request-queue doorbell behavior.
- `qla2x00_isp_reg_stat`, `qla_pci_set_eeh_busy`, `qla2x00_chip_is_down`, `qla2x00_abort_isp_cleanup`, `qla2x00_wait_for_sess_deletion`, `set_bit(ISP_ABORT_NEEDED, ...)`, and `qla2xxx_wake_dpc` integrate port isolation with PCI error handling, chip state, session teardown, and deferred adapter recovery.

## Risks and Edge Cases

- `qla24xx_get_fcp_prio` stops on a PID/WWPN match even if the entry lacks `FCP_PRIO_ENTRY_TAG_VALID`, so a later matching entry with a valid tag will not be considered.
- FCP priority match criteria ignore LUN range flags visible in `struct qla_fcp_prio_entry`; this chunk matches only PID pair or WWPN pair.
- `qla24xx_update_all_fcp_prio` returns only the last per-port result, which can misrepresent mixed success/failure across ports.
- Qpair ID allocation computes `find_first_zero_bit` before checking `ha->num_qpairs >= ha->max_qpairs`. If the bitmap and count ever diverge, the subsequent `set_bit(qpair_id, ...)` and map write rely on the count check being sufficient.
- On qpair creation, the chosen MSI-X vector is marked `in_use` before response/request queue creation. Failure unwinding clears it in this chunk, while lower-level response queue failures may also clear vector state through `qla25xx_free_rsp_que`; the shared ownership boundary is subtle.
- `qla2xxx_delete_qpair` frees the buffer pool before queue deletion. If queue deletion fails, the qpair remains mapped/listed but its buffer pool has already been freed.
- Statistics writers do not validate `data` or `size` directly; they assume the BSG caller precomputed and allocated a large enough buffer.
- `qla2x00_get_num_tgts` counts all `FCT_TARGET` ports, while `qla2xxx_get_ini_stats` only emits target entries that also have `fcport->rport`. If target ports without `rport` exist, the advertised `entry_count` can exceed the number of entries actually filled.
- `qla2xxx_get_tgt_stats` dereferences `rport->dd_data` as an `fc_port_t **` without local null checks; callers are expected to pass a valid rport associated with this driver.
- `qla2xxx_disable_port` sets `port_isolated` before the register-access check. If register access reports a PCI disconnect, the function returns `FAILED` with isolation still set.

## Unresolved Cross-Chunk References

- The chunk starts in the trailing comment for the previous function; the complete preamble and any earlier FCP priority helpers are in the preceding chunk.
- The lifecycle of `ha->fcp_prio_cfg` and the rules that validate `num_entries` are outside this range.
- The full semantics of `startqp`, firmware queue initialization, and how `qpairs_req_created`/`qpairs_rsp_created` are set or cleared are defined by queue-management code outside this chunk.
- The consumers of `vha->flags.qpairs_available`, `queue_pair_map`, CPU mapping, target qpair hints, and NVMe qpair selection are outside this range.
- The BSG request handlers that size buffers before calling the stats and port-management functions are outside this chunk.
- The DPC recovery path triggered by `ISP_ABORT_NEEDED` after port enable is outside this range.
