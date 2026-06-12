# Chunk Research: chunk_c0f6bf4ec98b_0002

Source path: `sources/linux/drivers/infiniband/hw/hfi1/chip.c`
Line range: 8253-15444

## Scope

This chunk is the central and final large slice of the HFI1 chip implementation. It covers interrupt dispatch, receive-context interrupt completion, 8051 firmware commands, LCB CSR access, link bring-up and link-state transitions, QSFP handling, receive-array/TID programming, fabric-manager tables, VL buffer-credit programming, receive context control, device and port counters, interrupt setup, chip reset/init sequencing, RSM/QoS/FECN/netdev receive mapping, per-context J_KEY/P_KEY checks, cleanup, ASIC peer sharing, PBC creation, and thermal shutdown handling.

The chunk starts inside the interrupt-source dispatch region and ends at the end of `handle_temp_err()`. Some interrupt tables and many callbacks invoked by this code are defined outside the range.

## APIs And Data

- Interrupt entry points: `general_interrupt()`, `sdma_interrupt()`, `receive_context_interrupt_napi()`, `receive_context_interrupt()`, and `receive_context_thread()` are IRQ handlers. `force_recv_intr()` can force a receive interrupt.
- Link and 8051 APIs: `read_physical_state()`, `read_logical_state()`, `read_lcb_csr()`, `write_lcb_csr()`, `load_8051_config()`, `read_8051_config()`, `write_host_interface_version()`, `read_misc_status()`, `hfi1_read_link_quality()`, `send_idle_sma()`, `start_link()`, `reset_qsfp()`, `qsfp_event()`, `init_qsfp_int()`, `bringup_serdes()`, `hfi1_quiet_serdes()`, `set_link_state()`, `driver_pstate()`, `driver_lstate()`, and `set_link_down_reason()`.
- Port configuration APIs: `hfi1_get_ib_cfg()`, `hfi1_set_ib_cfg()`, `fm_get_table()`, `fm_set_table()`, `set_buffer_control()`, `open_fill_data_vls()`, `stop_drain_data_vls()`, `assign_remote_cm_au_table()`, `create_pbc()`, and `opa_pstate_name()`.
- Receive APIs: `hfi1_put_tid()`, `hfi1_clear_tids()`, `lrh_max_header_bytes()`, `ns_to_cclock()`, `cclock_to_ns()`, `update_usrhead()`, `hdrqempty()`, `hfi1_validate_rcvhdrcnt()`, `set_hdrq_regs()`, and `hfi1_rcvctrl()`.
- Counter APIs: `hfi1_read_cntrs()`, `hfi1_read_portcntrs()`, `read_dev_cntr()`, `write_dev_cntr()`, `read_port_cntr()`, and `write_port_cntr()`.
- Init/cleanup APIs: `set_intr_bits()`, `remap_intr()`, `remap_sdma_interrupts()`, `reset_interrupts()`, `hfi1_init_ctxt()`, `hfi1_tempsense_rd()`, `hfi1_init_aip_rsm()`, `hfi1_deinit_aip_rsm()`, `hfi1_set_ctxt_jkey()`, `hfi1_clear_ctxt_jkey()`, `hfi1_set_ctxt_pkey()`, `hfi1_clear_ctxt_pkey()`, `hfi1_start_cleanup()`, and `hfi1_init_dd()`.
- Chunk-local data includes the small `lcb_cache[]`, `ib_cfg_name_strings[]`, link-state diagnostic string tables, VL arbitration cache helpers, `struct rsm_map_table`, `struct rsm_rule_data`, and thermal sensor constants.

## Control Flow

Interrupt flow starts with `general_interrupt()` reading masked CCE interrupt status registers, clearing set bits, then walking set bits through `is_interrupt()` and the external `is_table`. SDMA has its own vector path through `sdma_interrupt()`, which reads only the engine mask and calls `sdma_engine_interrupt()`. Receive interrupts share `receive_interrupt_common()`, then either schedule NAPI, process packets directly, or wake the threaded handler; all receive paths end by clearing the receive interrupt and forcing a new one if a packet arrived after the clear.

8051 command flow is serialized by `dd->dc8051_lock` in `do_8051_command()`. It refuses commands during DC shutdown, attempts one DC restart after a previous timeout, writes host-command CSRs in a two-step request-new sequence, polls for completion, extracts return data and return code, and clears the command register for the next caller.

Link flow centers on `set_link_state()`, guarded by `ppd->hls_lock`. It validates expected host-link-state transitions, drives physical state changes through the 8051, polls physical/logical state CSRs, updates `ppd->host_link_state`, updates userspace status flags, enables/disables RX, starts SDMA on active, and dispatches an IB port-active event after dropping the mutex. `goto_offline()` is the major helper for safe offline transitions, including LCB cache update, physical offline request, optional QSFP transmitter disable, LCB host access restore, logical-down verification, cooldown wait, link-up-change notification, and active-width reset.

Initialization flow in `hfi1_init_dd()` is staged: initialize per-port defaults, map PCIe, save PCI state, identify implementation, derive link/timeout parameters, read GUIDs, initialize shared ASIC data, reset/init chip CSRs, initialize EPROM/platform/firmware, perform optional PCIe Gen3 transition, initialize early chip state, allocate AIP RX data, size contexts, initialize RXE/TXE/other blocks, initialize affinity, send contexts, kernel contexts, ASPM, per-VL send contexts, SDMA, interrupts, completion vectors, LCB access, firmware load, thermal sensor, counters, receive error handling, and user refcount. Error paths unwind through labels that clean counters, receive errors, interrupts, RX data, PCIe state, and devdata.

## State And Data Effects

- Hardware CSRs are the dominant state target. The code writes CCE interrupt masks/maps/clears, DC/8051 command registers, LCB registers, DCC link config, QSFP ASIC GPIO/mask/invert registers, SEND/RCV/TXE/RXE CSRs, RSM rules and map tables, credit-merge tables, send-context checks, receive-context controls, and thermal polling registers.
- `struct hfi1_devdata` state updated here includes `gi_mask[]`, 8051 timeout/shutdown fields, context counts, RcvArray allocation geometry, send-context counts, counter buffers/name tables, synthetic-counter baselines, ASIC peer data, `icode`/revision/HFI id, receive interrupt timeout CSR value, board/serial/OUI strings, AIP RSM user count, and flags such as `HFI1_FORCED_FREEZE`.
- `struct hfi1_pportdata` state updated here includes link width/speed supported/enabled/active fields, VL counts, MTUs, CRC modes, thresholds, host link state, link enabled/ready flags, link-down reasons, QSFP retry/interrupt/cache state, VL arbitration caches, status page bits, `actual_vls_operational`, QoS shift, and current egress rate.
- Receive context state updated here includes header/eager/expected queue CSR bases and sizes, sequence counters, cached head values, receive timeout tuning, eager/expected TID array contents, NAPI scheduling, and tail-update address safety.
- Counter state uses allocated kernel buffers and per-CPU counters, plus synthetic shadow arrays to detect wrap/saturation for 32-bit and synthetic counters.

## Dependencies

- Register access depends on `read_csr()`, `write_csr()`, `read_kctxt_csr()`, `write_kctxt_csr()`, `read_uctxt_csr()`, `write_uctxt_csr()`, `writeq()`, `flush_wc()`, and the large CSR/mask macro set visible in surrounding headers/generated files.
- Interrupt dispatch depends on external interrupt-source definitions and handlers, especially `is_table`, `is_int` callbacks, MSI-X setup/cleanup helpers, SDMA interrupt helpers, and receive-context IRQ allocation in `msix.c`.
- Link management depends on external DC/LCB/firmware helpers such as `_dc_shutdown()`, `_dc_start()`, `dc_start()`, `dc_shutdown()`, `wait_fm_ready()`, `set_8051_lcb_access()`, `set_host_lcb_access()`, `acquire_lcb_access()`, `release_lcb_access()`, `fabric_serdes_reset()`, `tune_serdes()`, `load_firmware()`, and `hfi1_firmware_init()`.
- QSFP paths depend on module-presence/I2C helpers: `qsfp_mod_present()`, `one_qsfp_read()`, `set_qsfp_tx()`, `get_port_type()`, `acquire_chip_resource()`, `release_chip_resource()`, `qsfp_resource()`, and `set_up_i2c()`.
- Receive, send, and mapping paths depend on SDMA/PIO/context helpers including `sdma_map_init()`, `pio_map_init()`, `pio_send_control()`, `sc_wait()`, `sdma_wait()`, `pause_for_credit_return()`, `pio_select_send_context_vl()`, `sc_set_cr_threshold()`, `init_sc_pools_and_sizes()`, `init_send_contexts()`, `hfi1_create_kctxts()`, `init_pervl_scs()`, and netdev RMT helpers.
- Fabric-manager and MAD consumers call these APIs from `mad.c`, while open/close/user/netdev/init paths call `hfi1_rcvctrl()` and link setup APIs from other files in the same driver.

## Risks And Invariants

- `set_link_state()` must not be called from interrupt context because several branches sleep or poll for seconds. The function serializes with `ppd->hls_lock`; callers must tolerate long latency and strict transition validation.
- Receive interrupt EOI is race-sensitive: the code clears the receive interrupt, checks memory and then the hardware tail CSR, and forces a new interrupt if packets are present. Removing the local IRQ protection or the CSR fallback can lose receive wakeups.
- `do_8051_command()` is a central firmware command bottleneck. Timeout handling intentionally escalates from one DC restart to permanent command refusal; changing that policy can hide a stuck 8051 or cause repeated disruptive resets.
- LCB CSR access changes depending on host link state. During `HLS_UP` it goes through 8051, during transitional states only cached counters are available, and otherwise the host reads/writes directly. New callers must understand that `-EBUSY` can be a state artifact, not just an I/O failure.
- VL credit changes in `set_buffer_control()` follow a hardware-mandated ordering. The global/shared/dedicated limit lowering and status-clear waits are there to avoid credit loss; timeout handling logs and continues, explicitly leaving link-bounce recovery as a possible requirement.
- VL arbitration weight changes drain data VLs on non-A0 hardware while link is up. Failure to reopen VLs after successful drain would stall traffic; changing weights while FIFOs hold packets can strand packets on zero-weight VLs.
- `hfi1_rcvctrl()` encodes several hardware workarounds and ordering constraints: header queue memory is zeroed before enable, timeout/count are written after enable, dummy tail addresses are restored on disable, and the sticky `BlockedRHQFull` status workaround uses specific head writes.
- Init error unwinding is label-based and asymmetric in places, especially around firmware load/dispose, EPROM/platform state, counters, receive errors, MSI-X, and RX allocation. Adding resources in `hfi1_init_dd()` requires adding cleanup at the right label.
- `init_asic_data()` shares `asic_data` between peer HFIs under `hfi1_dev_table`; lifetime and peer discovery depend on GUID-derived identity and `hfi1_id`.
- Thermal critical handling bypasses the normal graceful link-state machinery for speed. It sets forced freeze, starts freeze handling, directly requests offline through 8051, and shuts down DC.

## Unresolved Cross-Chunk References

- The interrupt-source table and many interrupt handlers called by `is_interrupt()` are outside this chunk, so exact source-to-handler mapping is unresolved here.
- Several link-event paths that call `set_link_state()` are in earlier parts of `chip.c` and other files; this chunk shows the state machine implementation but not every event source.
- Counter table definitions `dev_cntrs[]`, `port_cntrs[]`, counter callback implementations, and many CSR constants are outside the range.
- Module parameters and globals such as `loopback`, `quick_linkup`, `num_vls`, `krcvqs`, `rcv_intr_count`, `rcv_intr_timeout`, `hfi1_cu`, `link_crc_mask`, `use_flr`, and capability macros are referenced but not defined in this chunk.
- `handle_temp_err()` is visible, but the interrupt/error path that calls it is outside the range.
- Cleanup after `hfi1_start_cleanup()` and final device removal sequencing are outside this chunk; this function is explicitly only the first cleanup stage.
