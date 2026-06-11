## `sources/bpf-next/drivers/target/target_core_pr.c`
Implements reservation enforcement for target core: legacy SPC-2 `RESERVE/RELEASE` plus SPC-3/4 persistent reservations (`PRIN`/`PROUT`), including APTPL persistence and backend passthrough hooks.

Important symbols are the registration/reservation helpers around `struct t10_pr_registration` and `struct t10_reservation`: `target_scsi2_reservation_*`, `target_scsi3_emulate_pr_in/out`, `target_check_reservation`, `core_scsi3_locate_pr_reg`, `__core_scsi3_add_registration`, `__core_scsi3_free_registration`, `core_scsi3_emulate_pro_*`, and APTPL helpers such as `core_scsi3_update_and_write_aptpl`. `enum register_type` and `enum preempt_type` encode SPC service-action variants; `pr_transport_id_holder` is the staging structure for `SPEC_I_PT`.

Dependencies are heavy on target core internals and fabric hooks: `target_nacl_find_deve`, `target_parse_pr_out_transport_id`, `core_get_se_deve_from_rtpi`, configfs dependency helpers, UA generation, and backend passthrough via `exec_cmd_ops->execute_pr_in/execute_pr_out`. Synchronization relies on `dev_reservation_lock`, `registration_lock`, `aptpl_reg_lock`, RCU lookups, `kref`, and the `pr_res_holders` atomic.

Integration role: this is the reservation policy engine used by frontends before normal CDB execution (`target_check_reservation`) and for explicit PR commands. It also serializes persistent state to `db_root/pr/aptpl_<unit_serial>` so registrations can be rehydrated when ACL/LUN objects reappear.

Risks: very stateful code with mixed spinlocks, RCU, atomics, and configfs dependency refs; `__core_scsi3_free_registration()` busy-waits on `pr_res_holders`; `SPEC_I_PT` and `ALL_TG_PT` flows have long error paths with many ref/releases; APTPL writes are synchronous file I/O from kernel code. Visible study hotspot: `core_scsi3_emulate_pro_register_and_move()` assigns `scope = pr_res_holder->pr_res_type` and later writes `pr_reg->pr_res_scope = scope`, which looks suspicious for scope propagation.

Study notes: trace by service action rather than top-to-bottom. A useful path set is `target_scsi3_emulate_pr_out` -> one `core_scsi3_emulate_pro_*` handler -> registration mutation -> APTPL update, plus `target_check_reservation` -> `target_scsi3_pr_reservation_check` -> `core_scsi3_pr_seq_non_holder` for fast-path access control.

## `sources/bpf-next/drivers/target/target_core_pr.h`
Small public header for reservation support. It defines the wire-level constants for `PERSISTENT_RESERVE_OUT` and `PERSISTENT_RESERVE_IN` service actions, supported scope/type codes, and APTPL string buffer sizes.

Important symbols are the `PRO_*`, `PRI_*`, `PR_SCOPE_LU_SCOPE`, and `PR_TYPE_*` macros. Exported APIs include the SPC-2 reservation entry points, APTPL registration helpers, PR emulation entry points, `target_check_reservation`, and `core_scsi3_pr_dump_type`.

Dependencies are minimal: Linux types plus `target_core_base.h` for the target-core data structures referenced by prototypes. This header is the contract between target-core reservation logic and the rest of the subsystem.

Integration role: centralizes the SCSI reservation opcode/service-action constants so both parser and backend code can use stable symbolic names. It also exposes the PR module’s externally callable lifecycle functions.

Risks/study notes: constants claim SPC-5 table origins while implementation comments often cite older SPC-4 revisions; when reading behavior, trust the `.c` code paths over the header. There is no struct definition here, so lifecycle details must be studied in `target_core_pr.c` and the base headers.

## `sources/bpf-next/drivers/target/target_core_pscsi.c`
Implements the `pscsi` backend, bridging target-core commands to an existing Linux SCSI device and request queue. This is the passthrough backend rather than an emulated storage engine.

Important symbols: `pscsi_ops` backend registration, HBA lifecycle (`pscsi_attach_hba`, `pscsi_detach_hba`, `pscsi_pmode_enable_hba`), device discovery/config (`pscsi_configure_device`, `pscsi_set/show_configfs_dev_params`), request execution (`pscsi_parse_cdb`, `pscsi_execute_cmd`, `pscsi_map_sg`, `pscsi_req_done`), and inquiry/VPD harvesting (`pscsi_set_inquiry_info`, `pscsi_get_inquiry_vpd_serial`, `pscsi_get_inquiry_vpd_device_ident`).

Dependencies are Linux SCSI midlayer/block layer APIs such as `scsi_host_lookup`, `scsi_execute_cmd`, `scsi_alloc_request`, `blk_execute_rq_nowait`, bio construction, and target-core passthrough helpers like `passthrough_parse_cdb`. The backend advertises `TRANSPORT_FLAG_PASSTHROUGH`, `TRANSPORT_FLAG_PASSTHROUGH_ALUA`, and `TRANSPORT_FLAG_PASSTHROUGH_PGR`, which affects reservation handling in `target_core_pr.c`.

Integration role: wraps a real `struct scsi_device` as a target-core `se_device`, exposes vendor/model/revision and VPD data into `t10_wwn`, and forwards most command execution into the lower SCSI stack. `pscsi_complete_cmd()` also post-processes mode pages and tape sense semantics for target-core expectations.

Risks: device setup has several mode-dependent ownership paths (`PHV_VIRTUAL_HOST_ID` vs `PHV_LLD_SCSI_HOST_NO`); request SG mapping manually assembles bios and rejects SG elements spanning page boundaries; completion behavior depends on backend sense data validity; tape special cases modify `sector_size` dynamically. Because PGR passthrough is enabled by default, reservation behavior is split between this backend and the lower device.

Study notes: start from `pscsi_ops`, then follow `configure_device` to see how a Linux SCSI device becomes a target backend, and `pscsi_execute_cmd`/`pscsi_req_done` to see the steady-state I/O path. Tape and mode-sense handling are the main backend-specific quirks.

## `sources/bpf-next/drivers/target/target_core_pscsi.h`
Defines the private data structures and constants for the `pscsi` backend.

Important symbols: version/timeouts (`PSCSI_VERSION`, `PS_RETRY`, `PS_TIMEOUT_DISK`, `PS_TIMEOUT_OTHER`), config flags (`PDF_HAS_*`), `struct pscsi_dev_virt`, `struct pscsi_hba_virt`, and the `phv_modes_t` mode enum controlling whether the backend references a virtual host id or an attached low-level `Scsi_Host`.

Dependencies are target-core base types, kernel cacheline alignment macros, and forward declarations for `struct file`, `struct scsi_device`, and `struct Scsi_Host`.

Integration role: `pscsi_dev_virt` embeds `struct se_device`, so the `.c` file can recover backend-private state with `container_of`. The flag bits drive configfs parameter validation and attach/configure logic.

Risks/study notes: the header itself is straightforward, but understanding which fields are valid in which mode matters; `pdv_bdev_file`, `pdv_sd`, and `pdv_lld_host` have distinct ownership/release paths. The `PDF_HAS_VPD_*` flags are defined here but VPD persistence is mainly handled in the `.c` file.

## `sources/bpf-next/drivers/target/target_core_rd.c`
Implements the in-memory `rd_mcp` ramdisk backend. It allocates page-backed scatterlist tables, serves read/write I/O by memcpy, and optionally maintains separate protection-information storage.

Important symbols: backend lifecycle via `rd_mcp_ops`, memory management helpers (`rd_build_device_space`, `rd_allocate_sgl_table`, `rd_release_device_space`, `rd_get_sg_table`), data path (`rd_execute_rw`), protection path (`rd_build_prot_space`, `rd_do_prot_rw`, `rd_init_prot`, `rd_free_prot`), and configfs parsing/showing (`rd_set/show_configfs_dev_params`).

Dependencies are target-core SBC helpers (`sbc_parse_cdb`, `sbc_dif_verify`, `sbc_dif_copy_prot`, `sbc_get_device_type`), SG iteration APIs, page allocation/mapping, and target backend registration. Unlike `pscsi`, this backend is self-contained and does not rely on lower hardware.

Integration role: provides a simple memory-backed target device with fixed block size and large queue depth, useful for testing or nonpersistent storage. `rd_parse_cdb` delegates opcode parsing to SBC and installs `rd_execute_rw` as the backend read/write engine.

Risks: allocation paths can reserve large numbers of pages and SG tables; `rd_build_device_space()` sets `sg_table_count` before full allocation succeeds, so cleanup correctness depends on partially initialized table state; `RDF_NULLIO` changes semantics by completing I/O without backing storage; protection buffers are sized separately and must stay consistent with `prot_length`/block size. Data movement is page/offset sensitive, so off-by-one issues are worth tracing carefully.

Study notes: the core mental model is “LBA -> byte offset -> page index + page offset -> SG table lookup -> memcpy”. For T10-PI support, pair `rd_do_prot_rw()` with the DIF helpers in `target_core_sbc.c`.

## `sources/bpf-next/drivers/target/target_core_rd.h`
Private header for the ramdisk backend. It defines backend versions, allocation/block-size constants, device flags, and the in-memory layout structs.

Important symbols: `RD_MAX_ALLOCATION_SIZE`, `RD_BLOCKSIZE`, queue-depth constants, flag bits `RDF_HAS_PAGE_COUNT`/`RDF_NULLIO`/`RDF_DUMMY`, `struct rd_dev_sg_table`, `struct rd_dev`, and `struct rd_host`. It also declares `rd_module_init/exit`.

Dependencies are minimal: target-core base types, module/types headers, and cacheline alignment support.

Integration role: `struct rd_dev` embeds `struct se_device` and tracks both normal-data and protection-data SG table arrays; `struct rd_host` supplies per-HBA numbering. Constants here directly shape the allocator behavior in `target_core_rd.c`.

Risks/study notes: `RD_MAX_ALLOCATION_SIZE` implicitly determines SG table fanout and lookup math, so changes there ripple into `rd_get_sg_table`/`rd_get_prot_table`. `RDF_DUMMY` changes reported SCSI device type to `0x3f`, which matters for initiator-visible behavior.

## `sources/bpf-next/drivers/target/target_core_sbc.c`
Core SCSI Block Commands parser/emulation layer for target-core block devices. It validates CDBs, computes transfer sizes/LBAs, wires commands to backend `exec_cmd_ops`, and emulates some standard SBC commands in-core.

Important symbols: `sbc_parse_cdb` as the main dispatcher; emulators such as `sbc_emulate_readcapacity`, `sbc_emulate_readcapacity_16`, `sbc_emulate_startstop`, `sbc_execute_unmap`, and `sbc_emulate_noop`; write-same helpers; COMPARE AND WRITE path (`sbc_compare_and_write`, `compare_and_write_callback`, `compare_and_write_do_cmp`); and T10-PI helpers (`sbc_check_prot`, `sbc_set_prot_op_checks`, `sbc_dif_generate`, `sbc_dif_verify`, `sbc_dif_copy_prot`).

Dependencies are target-core command infrastructure, backend-provided `exec_cmd_ops`, SPC-layer parsing (`spc_parse_cdb`), ALUA/report-referrals emulation, and kernel CRC/T10-PI helpers. This file is backend-agnostic: real I/O is delegated through `ops->execute_rw`, `execute_unmap`, `execute_write_same`, `execute_sync_cache`, etc.

Integration role: every SBC-like backend uses this as the common front end. It transforms wire CDBs into normalized `se_cmd` fields (`t_task_lba`, `data_length`, protection metadata, flags) and sets `cmd->execute_cmd` to either an emulation helper or a backend callback.

Risks: many command families share common checks, so subtle field interpretation bugs can affect several opcodes. Protection handling mutates `cmd->data_length` when protection bytes are present. COMPARE AND WRITE is especially stateful: it serializes through `dev->caw_sem`, issues a read first, compares SG payloads, then rewrites the command state for the write phase.

Study notes: read `sbc_parse_cdb` as a table-driven decoder. The most important subtopics are LBA/sector extraction helpers, `sbc_check_prot` for T10-PI semantics, and the special multi-phase flows for `UNMAP`, `WRITE SAME`, and `COMPARE AND WRITE`.
