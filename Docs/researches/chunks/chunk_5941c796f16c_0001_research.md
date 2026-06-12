# Chunk Research: chunk_5941c796f16c_0001

Source path: `sources/linux/drivers/infiniband/hw/hfi1/chip.c`
Line range: 1-8252

## Scope

This chunk covers the beginning of the HFI1 chip-specific driver implementation through the interrupt-source dispatch table declaration. It includes module parameters, register/error/counter metadata tables, CSR access helpers, counter accessor plumbing, first-level error interrupt handlers, LCB/8051 ownership control, link bring-up/down workqueue handlers, freeze recovery, link-width/CRC negotiation, DCC/LCB/8051 interrupt handling, and receive/SDMA/send-credit interrupt handlers. The chunk ends immediately after `is_table[]` and before the comment introducing the generic interrupt-source interrupt routine.

## APIs and Exports

- Module parameters exposed from this chunk:
  - `num_vls`, default `HFI1_MAX_VLS_SUPPORTED`, controls virtual lane count.
  - `rcv_intr_timeout`, default about 840 ns, controls receive interrupt mitigation timeout.
  - `rcv_intr_count`, default 16, controls receive interrupt mitigation count.
  - `link_crc_mask`, default `SUPPORTED_CRCS`, controls enabled link CRC modes.
  - `loopback`, named module parameter, selects serdes or external cable loopback.
- Global tunables visible without module parameter registration in this chunk include `rcv_intr_dynamic`, `quick_linkup`, and static controls `crc_14b_sideband` and `use_flr`.
- Public functions defined in this line range:
  - `read_csr()`, `write_csr()`, and `get_csr_addr()` abstract CSR BAR offset access, selecting `kregbase1` or `kregbase2` via `dd->base2_start`.
  - `get_all_cpu_total()` sums a per-CPU software counter across possible CPUs.
  - `is_ax()` and `is_bx()` classify chip revisions from `dd->revision`.
  - `is_urg_masked()` reads the interrupt mask for a receive context urgent interrupt.
  - `acquire_lcb_access()` and `release_lcb_access()` arbitrate host/8051 access to LCB CSRs.
  - `set_up_vau()`, `set_up_vl15()`, and `reset_link_credits()` program send credit allocation units and VL15/global credit state.
  - Workqueue entry points: `handle_sma_message()`, `handle_freeze()`, `handle_link_up()`, `handle_link_down()`, `handle_link_bounce()`, `handle_verify_cap()`, and `handle_link_downgrade()`.
  - `start_freeze_handling()` starts SPC freeze recovery from interrupt handlers.
  - `port_ltp_to_cap()` converts OPA Port LTP CRC mode bits to capability bits.
  - `get_linkup_link_widths()` initializes active and downgrade link width state after link-up.
  - `apply_link_downgrade_policy()` validates active Tx/Rx downgraded widths against policy and may bounce the link.
- Static APIs in this chunk provide error-string formatting, interrupt source naming, counter read/write accessors, DCC/LCB/8051 handlers, and local state transitions.

## Data Tables and Metadata

- `struct flag_table` maps register bit masks to diagnostic strings and optional consequence flags. It feeds `flag_string()` and the per-register string helpers.
- Error flag tables cover CCE, MISC, PIO, SDMA, send egress status/info, TXE send status, send-context status, RXE, DCC, LCB, DC8051, and DC8051 informational fields. Several aggregate masks, such as `ALL_PIO_FREEZE_ERR`, `ALL_SDMA_FREEZE_ERR`, `ALL_TXE_EGRESS_FREEZE_ERR`, and `ALL_RXE_FREEZE_ERR`, drive freeze recovery decisions.
- `struct err_reg_info` describes second-tier interrupt registers using status, clear, mask, handler, and description fields. `misc_errs[]`, `sdma_eng_err`, `various_err[]`, and `dc_errs[]` bind interrupt source ranges to status registers and handlers.
- `struct cntr_entry` plus `dev_cntrs[]` and `port_cntrs[]` define the counter namespace. Entries identify a display name, CSR offset or software backing, flags such as `CNTR_32BIT`, `CNTR_SYNTH`, `CNTR_VL`, `CNTR_SDMA`, and a callback that performs read/write operations.
- The counter accessor layer supports:
  - Direct 32-bit and 64-bit CSR access for device and port counters.
  - SDMA-engine-indexed counters.
  - LCB counters through `read_lcb_csr()`/`write_lcb_csr()`.
  - Software counters in `hfi1_devdata`, `hfi1_pportdata`, verbs state, and per-CPU counters with zero-baseline tracking.
  - Large sets of error-bit software counters backed by arrays such as `misc_err_status_cnt`, `cce_err_status_cnt`, `rcv_err_status_cnt`, `send_pio_err_status_cnt`, `send_dma_err_status_cnt`, `send_egress_err_status_cnt`, `send_err_status_cnt`, `sw_ctxt_err_status_cnt`, and `sw_send_dma_eng_err_status_cnt`.
- `is_table[]` maps logical interrupt source ranges to name-formatting functions and handling functions for general errors, SDMA engine errors, send-context errors, SDMA interrupts, various interrupts, DC interrupts, receive available/urgent interrupts, send credit interrupts, and reserved ranges.

## Control Flow

- CSR access is centralized through `hfi1_addr_from_offset()`. `read_csr()` returns all ones if the device is not present; `write_csr()` silently skips writes if absent and warns on writes into the receive array address window.
- Counter control flow is table-driven: external readers can select a device or port counter entry, and the entry callback validates VL/SDMA parameters, computes CSR offsets, reads/writes hardware, or reads/writes software state. Per-CPU counters can only be zeroed on write.
- Error interrupt handling is layered:
  - `is_misc_err_int()`, `is_sdma_eng_err_int()`, `is_various_int()`, and `is_dc_int()` decode logical interrupt sources to `err_reg_info` entries.
  - `interrupt_clear_down()` repeatedly reads a second-tier status register, writes the corresponding clear register, calls the handler, and masks repeating bits after `MAX_CLEAR_COUNT`.
  - Per-register handlers log decoded flags, update software counters, and trigger recovery when required.
- Freeze recovery starts when CCE/RXE/PIO/SDMA/egress handlers detect freeze-causing bits. `start_freeze_handling()` optionally self-freezes SPC, marks `HFI1_FROZEN`, notifies SDMA, halts enabled send contexts, signals user space, and queues `freeze_work` unless recovery is aborted. `handle_freeze()` waits for hardware frozen state, runs PIO/SDMA/RXE freeze steps, unfreezes hardware, applies an A0 extra freeze/unfreeze cycle, restores kernel PIO/SDMA/RXE operation, clears `HFI1_FROZEN`, and wakes waiters.
- Send-context error interrupts are special: `is_sendctxt_err_int()` halts the context and leaves clear-down to later restart work. Kernel contexts queue `halt_work`; user contexts must request restart through the driver.
- QSFP interrupts in `handle_qsfp_int()` update cable-cache state, invert module-present interrupt polarity, set offline-disabled reasons, queue link-down work if removal happens while polling, and queue QSFP work when a module is present.
- LCB access is reference-counted under `ppd->hls_lock`. `acquire_lcb_access()` refuses access when the host link state is down, requests host ownership through an 8051 command, sets the selector, and increments `dd->lcb_access_count`. `release_lcb_access()` restores 8051 ownership when the count drops from one to zero and attempts to recover host access if granting back fails.
- DC/LCB lifecycle helpers shut down or restart the 8051/LCB path. `_dc_shutdown()` expects `dd->dc8051_lock`, sets `dd->dc_shutdown`, shuts down LCB with abort semantics, and resets the 8051. `_dc_start()` reverses this, waits for firmware readiness, restores reset and LCB error-enable state, and clears `dd->dc_shutdown`.
- `handle_verify_cap()` is the main link capability negotiation worker. It enters verify-cap state, shuts down LCB, applies FPGA-serdes adjustments, reads remote PHY/fabric/link/device fields from 8051-backed state, chooses vAU/VL15/CRC mode/link speed, configures sideband credit for 14B CRC when enabled, caches Port LTP CRC fields, assigns remote credit-return AU tables, applies A0 link-kill workarounds, resets LCB FIFOs, masks LCB errors, gives 8051 LCB access, and moves to `HLS_GOING_UP`.
- Link-up handling sets `HLS_UP_INIT`, caches round-trip LTP count, clears link-up counters, resets link defaults, programs cached VL15 credits except in quick-linkup/simulator paths, and bounces if active speed violates enabled policy.
- Link-down handling moves offline before 8051 access, reads/downconverts local and neighbor reasons when the link had been up, records SMA-visible reason fields, resets neighbor cache, disables receive port, and either powers down DC for missing QSFP modules or restarts link bring-up.
- Link downgrade handling refreshes active lane widths through 8051 registers, applies policy under `hls_lock`, bounces on disabled/out-of-policy downgrade, and updates transmit wait counters on accepted downgrades.
- `handle_8051_interrupt()` decodes firmware-set information and host-message bits. It queues SMA, link-up, verify-cap, link-down, and link-downgrade work; services external-device requests; counts unknown frames; suppresses duplicate link-down queueing via `is_link_down_queued`; and masks the lost-heartbeat interrupt after first report.
- `handle_dcc_err()` records first uncorrectable/fmconfig/rcvport error info for later management queries, logs decoded reason text, increments link-down count for link errors, honors `port_error_action` bounce masks, suppresses selected fault-injection noise, and queues link bounce when configured.
- Receive available and urgent interrupts both resolve a receive context by index, call `handle_user_interrupt()`, and put the context reference; out-of-range or missing contexts log errors.
- SDMA grouped interrupts identify interrupt type and engine from `source / TXE_NUM_SDMA_ENGINES` and `source % TXE_NUM_SDMA_ENGINES`, then call `sdma_engine_interrupt()` if valid.

## State and Synchronization

- Device state touched directly includes `dd->flags`, BAR bases, revision fields, `dd->per_sdma`, send context arrays, receive context counts, link/DC state fields, LCB access count, cached VL15 buffer credits, error-info fields, counter arrays, software counters, and the freeze event queue.
- Port state touched includes host link state, link speed/width active and policy fields, QSFP cache flags, offline-disabled reason, link-down reason fields, P_Key slots, unknown-frame count, port transmit discard counters, and workqueue items.
- Locking and concurrency:
  - `ppd->hls_lock` serializes LCB ownership transitions and link-state-sensitive downgrade policy.
  - `dd->dc8051_lock` serializes DC shutdown/start.
  - `dd->rcvctrl_lock` protects read-modify-write updates to `RCV_CTRL`.
  - `ppd->qsfp_info.qsfp_lock` protects QSFP cache and interrupt flags.
  - `dd->sc_lock` protects send context lookup and halt transition in send-context error handling.
  - RCU protects reads of `dd->sdma_map` in `engine_to_vl()`.
  - Workqueues move long-running link/freeze/QSFP tasks out of interrupt context.
  - `xchg(&ppd->is_link_down_queued, ...)` coalesces link-down work.
- Timers: `init_rcverr()` initializes `dd->rcverr_timer`, and `update_rcverr_timer()` periodically checks receive overflow counters for configured PortErrorAction link bounce.

## Dependencies

- Linux kernel facilities: PCI/MMIO `readq`/`writeq`, timers, workqueues, mutexes/spinlocks, RCU, per-CPU counters, bit helpers, module parameters, and delay/sleep APIs.
- HFI1-local headers provide register offsets/masks, link-state constants, data structures, work items, and helper APIs through `hfi.h`, `trace.h`, `mad.h`, `pio.h`, `sdma.h`, `eprom.h`, `efivar.h`, `platform.h`, `aspm.h`, `affinity.h`, `debugfs.h`, `fault.h`, and `netdev.h`.
- Hardware-facing dependencies visible in this chunk include CCE, RXE, TXE PIO/SDMA/egress, DCC, LCB, DC8051, QSFP, receive-context, send-context, and counter CSRs.
- Cross-module calls include PIO freeze/unfreeze and credit helpers, SDMA interrupt/freeze/error helpers, receive-context get/put/control helpers, user interrupt dispatch, QSFP presence/work helpers, link-state setters/starters, 8051 command helpers, LCB CSR helpers, management/event helpers, and verbs/debug/fault helpers.

## Risks and Edge Cases

- `interrupt_clear_down()` masks bits after repeated clear attempts. This prevents interrupt storms but can hide persistent hardware failures until external diagnostics inspect masks/logs.
- Several error-info fields store only the first event while the status bit is clear; later hardware errors may be logged but not captured for management state until another component clears those fields.
- Egress error attribution is approximate by design because `SEND_EGRESS_ERR_INFO` is one shared bitfield. Multiple packets, repeated same-bit errors, or errors across VLs can be collapsed or attributed to the triggering VL.
- `acquire_lcb_access()` spins with `udelay(1)` when `sleep_ok` is false. Non-sleeping callers can busy-wait behind `hls_lock`.
- `rxe_freeze()` assumes `hfi1_rcd_get_by_index()` returns a usable context before passing it to `hfi1_rcvctrl()`; this chunk does not show whether all indices are guaranteed populated during freeze.
- Link-up handling enforces speed policy after announcing `HLS_UP_INIT`, then bounces. Consumers observing the transient up-init state may need to tolerate immediate down/restart.
- `apply_link_downgrade_policy()` waits up to roughly 1000 short sleeps for `HLS_GOING_UP` to resolve while holding and releasing `hls_lock`; behavior under slow firmware link-up is timeout-and-ignore unless policy later triggers a bounce.
- `handle_8051_interrupt()` treats many firmware info bits as informational. Unknown or unexpected host messages are logged but do not force recovery unless they map to known link-down/LNI paths.
- Lost 8051 heartbeat interrupt is disabled after first report to stop repeated interrupts, so recovery must depend on other paths or operator intervention.
- Many hardware workarounds are revision or emulator specific. Incorrect `dd->icode`, `dd->irev`, `dd->dc8051_ver`, or revision fields could select unsafe link/LCB behavior.
- `write_csr()` protects only one receive-array address window by `WARN_ON`; other invalid offsets depend on caller discipline and register definitions.

## Unresolved Cross-Chunk References

- The chunk forward-declares or calls many functions whose definitions are outside lines 1-8252, including `encoded_size()`, `chip_to_opa_lstate()`, `set_physical_link_state()`, `read_vc_remote_phy()`, `read_vc_remote_fabric()`, `read_vc_remote_link_width()`, `read_vc_local_link_mode()`, `read_remote_device_id()`, `read_local_lni()`, `read_tx_settings()`, `set_partition_keys()`, `link_state_name()`, `link_state_reason_name()`, `do_8051_command()`, `read_idle_sma()`, `thermal_init()`, wait-for-link helpers, `read_planned_down_reason_code()`, `read_link_down_reason()`, `handle_temp_err()`, `qos_rmt_entries()`, `wait_link_transfer_active()`, `clear_rsm_rule()`, and likely the generic interrupt dispatcher after `is_table[]`.
- Counter read/write API entry points that consume `dev_cntrs[]` and `port_cntrs[]`, plus any debugfs/sysfs exposure of counter names and flags, are outside this chunk.
- The actual definitions of `read_lcb_csr()`, `write_lcb_csr()`, `wait_fm_ready()`, `assign_remote_cm_au_table()`, `read_ltp_rtt()`, `clear_linkup_counters()`, `active_egress_rate()`, `get_xmit_wait_counters()`, and `set_link_down_reason()` are not in this chunk, so exact hardware sequencing and error propagation need later chunks.
- The chunk ends before the top-level interrupt routine that presumably walks `is_table[]`, so source-bit decoding, interrupt acknowledgement order, threading model, and masking semantics remain unresolved.
- Initialization and teardown callers for `init_rcverr()`, `free_rcverr()`, `init_lcb_access()`, workqueue setup, interrupt setup, and module/device lifecycle are outside this range.
