# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/chip.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/infiniband/hw/hfi1/chip.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/infiniband/hw/hfi1/chip.c/chunk-2eb12cd1ab6f-00001-of-00002_research.md` |
| 2 | 262144-460479 | `Docs/researches/chunks/sources/bpf-next/drivers/infiniband/hw/hfi1/chip.c/chunk-2eb12cd1ab6f-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2eb12cd1ab6f-00001-of-00002`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/chip.c`

**Purpose:**  
This chunk is the front half of the HFI1 chip-specific driver implementation. It configures module tunables, hardware register access, interrupt/error decoding, counter plumbing, link bring-up/down handling, LCB/DC8051 coordination, SPC freeze recovery, QSFP events, and OPA link capability negotiation for Intel/Cornelis HFI hardware.

**Important symbols/configuration:**

- Module parameters:
  - `num_vls`: virtual lanes, default `HFI1_MAX_VLS_SUPPORTED`.
  - `rcv_intr_timeout`, `rcv_intr_count`: receive interrupt mitigation tuning.
  - `link_crc_mask`: enabled link CRC capabilities.
  - `loopback`: serdes/external cable loopback mode.
  - Internal tunables include `rcv_intr_dynamic`, `crc_14b_sideband`, `use_flr`, `quick_linkup`.
- Hardware register access:
  - `hfi1_addr_from_offset()`, `read_csr()`, `write_csr()`, `get_csr_addr()`.
  - `write_csr()` refuses writes into `RCV_ARRAY` before `base2_start`, guarded by `WARN_ON`.
- Error description infrastructure:
  - `struct flag_table`, `FLAG_ENTRY`, `FLAG_ENTRY0`.
  - Many static flag tables map CSR bitmasks to printable diagnostics: CCE, RXE, PIO, SDMA, egress, DCC, LCB, DC8051.
  - Freeze masks such as `ALL_RXE_FREEZE_ERR`, `ALL_PIO_FREEZE_ERR`, `ALL_SDMA_FREEZE_ERR`, `ALL_TXE_EGRESS_FREEZE_ERR`.
- Interrupt routing:
  - `struct err_reg_info` abstracts second-tier status/clear/mask CSR handling.
  - `misc_errs`, `various_err`, `dc_errs`, `sdma_eng_err` describe interrupt sub-registers and handlers.
  - `is_table[]` maps interrupt source ranges to name functions and dispatch functions.
- Counter system:
  - `struct cntr_entry` represents named hardware/software counters.
  - `dev_cntrs[]` and `port_cntrs[]` define device and port counter tables.
  - Accessors handle 32/64-bit CSRs, per-VL counters, SDMA counters, LCB counters, software counters, percpu counters, and synthesized IB port counters.
- Link/DC/LCB handling:
  - `acquire_lcb_access()` / `release_lcb_access()` coordinate host vs 8051 LCB CSR ownership.
  - `dc_shutdown()`, `dc_start()`, `lcb_shutdown()`, `adjust_lcb_for_fpga_serdes()`.
  - Workqueue handlers: `handle_link_up()`, `handle_link_down()`, `handle_link_bounce()`, `handle_verify_cap()`, `handle_link_downgrade()`, `handle_sma_message()`.
- Freeze recovery:
  - `start_freeze_handling()` marks device frozen, halts send contexts, notifies SDMA/user space, and queues `handle_freeze()`.
  - `handle_freeze()` performs PIO/SDMA/RXE freeze/unfreeze sequencing and clears `HFI1_FROZEN`.

**Dependencies and integration role:**

- Kernel APIs: PCI/MMIO (`readq`, `writeq`), timers, workqueues, mutex/spinlock locking, RCU, percpu counters, module parameters.
- HFI1 internal headers provide register definitions, masks, device structures, SDMA/PIO/link helpers, QSFP helpers, debug/fault helpers, and IB/OPA integration.
- This file sits at the hardware-control center of the driver: lower-level register definitions and helpers feed into it, while upper layers consume its counters, link state transitions, interrupt handling, and device recovery behavior.
- Workqueue-based handlers separate long-running link/freeze/firmware operations from interrupt context.

**Risks and sharp edges:**

- Many counters depend on strict bit-position alignment between hardware status CSRs, `*_status_cnt[]` arrays, enum indexes, and `dev_cntrs[]` entries. A mismatch silently reports wrong telemetry.
- Several names contain apparent typos or legacy spellings, e.g. `partiy`, `fifi`, `tranlation`, `Soure`, `vaulue`; these may be ABI/debugfs-visible if exposed through counter names.
- `interrupt_clear_down()` masks repeating error bits after `MAX_CLEAR_COUNT`; useful for interrupt storms, but can hide persistent hardware faults after logging once.
- Egress error attribution is explicitly approximate: one info register may aggregate multiple packets/VLs before software clears it.
- LCB access relies on `hls_lock`, `lcb_access_count`, and 8051 command success. Failed release restores host access but leaves careful recovery semantics to callers.
- `acquire_lcb_access(..., sleep_ok=false)` busy-waits on `mutex_trylock()` with `udelay(1)`, which is intentional but latency-sensitive.
- Freeze recovery order is delicate: send contexts are halted, RXE is disabled, hardware is unfrozen, then kernel contexts are restored. The comment states `HFI1_FROZEN` must remain set until global register restoration completes.
- Some behaviors are revision-specific: `is_ax()`, `is_bx()`, emulator checks, DC8051 firmware version checks, and AX-only workarounds. These paths are high-risk for hardware generation changes.

**Study notes:**

- Start with the CSR access layer, then `err_reg_info`/`is_table[]`, then the individual handlers. That gives the interrupt flow: top-level source → source range dispatch → second-tier CSR clear-down → block-specific handler.
- For counters, read `struct cntr_entry`, the `*_CNTR_ELEM` macros, then `dev_cntrs[]`/`port_cntrs[]`; most accessor functions are repetitive bit-index bridges into device state arrays.
- For link management, follow the workqueue path: `handle_8051_interrupt()` queues verify-cap/link-up/link-down/downgrade work, and those handlers update link state, credits, CRC mode, widths, and counters.
- For recovery behavior, follow `start_freeze_handling()` into `handle_freeze()` and note which errors trigger freeze through the `ALL_*_FREEZE_ERR` masks.
- This is a partial file view; later definitions after the truncated `is_table[]` usage are not visible here, so initialization, registration, and some forward-declared helper implementations are outside this chunk.

### Chunk 2: `chunk-2eb12cd1ab6f-00002-of-00002`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/chip.c`

This chunk is the driver’s main hardware-control layer for the HFI1 ASIC after low-level definitions are already in place. It covers interrupt dispatch, receive-context interrupt completion, DC/8051 command transport, LCB/QSFP/link bring-up and teardown, fabric-manager tables, receive/send context programming, counter infrastructure, chip reset/init, and thermal shutdown. The visible code is operational rather than declarative: it translates driver state into CSR writes, polls hardware state transitions, and coordinates firmware-managed link behavior.

Important symbols and configuration:
- Interrupt path:
  - `general_interrupt()` scans `CCE_INT_STATUS` masked by `dd->gi_mask[]`, clears bits, and dispatches each set source through `is_interrupt()`.
  - `sdma_interrupt()` is a dedicated hot-path handler for one SDMA engine using `sde->imask`.
  - Receive IRQ handling is split across `receive_context_interrupt_napi()`, `receive_context_interrupt()`, `receive_context_thread()`, and `hfi1_netdev_rx_napi()`.
  - End-of-interrupt logic is careful: `clear_recv_intr()`, `check_packet_present()`, `force_recv_intr()`, `__hfi1_rcd_eoi_intr()`, `hfi1_rcd_eoi_intr()`.
- 8051 / LCB access:
  - `do_8051_command()` is the serialized host-command transport guarded by `dd->dc8051_lock`; it detects stuck firmware (`dd->dc8051_timed_out`) and may reset/restart the whole DC block.
  - `read_lcb_csr()` / `write_lcb_csr()` switch between direct host access, 8051-mediated access, or cached values based on `ppd->host_link_state`.
  - `lcb_cache[]` caches a few counters for periods where the LCB is inaccessible.
  - `load_8051_config()` / `read_8051_config()` expose firmware “registers” used by verify-capability/link negotiation helpers.
- Link bring-up/state machine:
  - `set_link_state()` is the core host-side state machine around `HLS_*` values and transitions through OFFLINE, POLL, VERIFY_CAP, GOING_UP, INIT, ARMED, ACTIVE, DISABLE.
  - `goto_offline()` handles the full OFFLINE transition, including waiting for firmware readiness, restoring host LCB access, and emitting link-failure diagnostics with `check_lni_states()`.
  - `start_link()`, `bringup_serdes()`, `set_local_link_attributes()`, `do_quick_linkup()`, `init_loopback()`, `set_physical_link_state()` implement start/link-training policy.
  - Logical/physical state conversion helpers are explicit: `driver_pstate()`, `driver_lstate()`, `chip_to_opa_pstate()`, `chip_to_opa_lstate()`, `opa_pstate_name()`.
- QSFP handling:
  - `reset_qsfp()`, `wait_for_qsfp_init()`, `set_qsfp_int_n()`, `qsfp_event()`, `init_qsfp_int()`, `handle_qsfp_error_conditions()`.
  - `try_start_link()` defers link bring-up until a QSFP read succeeds, with bounded retries.
- FM / port configuration:
  - `hfi1_get_ib_cfg()` / `hfi1_set_ib_cfg()` are the visible port-config API.
  - `set_send_length()` derives wire-length limits from per-VL MTUs and receive-header size.
  - `set_lidlmc()` programs LID/LMC checks into both send contexts and SDMA.
  - VL arbitration and buffer control are implemented via `fm_get_table()`, `fm_set_table()`, `set_vl_weights()`, `set_buffer_control()`, `set_sc2vlnt()`, and cache helpers for VL-arb tables.
- Context programming / receive path:
  - `hfi1_put_tid()`, `hfi1_clear_tids()` program the receive array, with explicit write-combining flush policy.
  - `set_hdrq_regs()` and `hfi1_rcvctrl()` fully program per-context queue geometry, eager/TID bases, interrupt-enable bits, tail updates, drop policy, and one-packet-per-eager mode.
  - `update_usrhead()` optionally auto-tunes interrupt timeout via `adjust_rcv_timeout()`.
- Counters and synthetic counters:
  - `hfi1_read_cntrs()`, `hfi1_read_portcntrs()`, `read_dev_cntr()`, `write_dev_cntr()`, `read_port_cntr()`, `write_port_cntr()`.
  - `do_update_synth_timer()` periodically snapshots selected hardware counters to extend/saturate synthetic 32-bit counters.
  - `init_cntrs()` dynamically sizes counter-name/value arrays based on enabled counters, VL count, SDMA engine count, and receive-context count.
- Reset / initialization:
  - `init_chip()` performs chip reset either via FLR or explicit CSR reset helpers (`reset_cce_csrs()`, `reset_txe_csrs()`, `reset_rxe_csrs()`, `reset_misc_csrs()`), then re-enables QSFP pins and chip resources.
  - `write_uninitialized_csrs_and_memories()` proactively writes CSRs/memories that power up with undefined ECC/parity.
  - `init_rxe()`, `init_txe()`, `init_other()`, `init_sc2vl_tables()`, `init_qpmap_table()`, `init_qos()`, `init_fecn_handling()` establish receive/send routing and error masks.
  - `hfi1_init_dd()` is the top-level device init sequence coordinating PCIe setup, firmware, ASIC sharing, contexts, interrupts, thermal, and counters.
- Safety/thermal:
  - `thermal_init()` initializes the thermal sensor over SBus only on RTL silicon.
  - `handle_temp_err()` forces freeze and aggressively drives link/DC shutdown on critical temperature.

Dependencies and integration role:
- The code is tightly coupled to CSR accessors (`read_csr`, `write_csr`, `read_kctxt_csr`, `write_kctxt_csr`, `read_uctxt_csr`, `write_uctxt_csr`) and many driver subsystems not shown here: SDMA, ASPM, PCIe reset/restore, firmware load, QSFP I2C helpers, netdev/AIP receive queues, chip-resource locking, link policy, tracing, and verbs/IB event dispatch.
- `struct hfi1_devdata`, `struct hfi1_pportdata`, and `struct hfi1_ctxtdata` are the central integration objects. Most routines mutate shared device/port/context state and then mirror it into hardware CSRs.
- Fabric-manager-facing behavior is embedded here: MTU/VL buffers, SC/VL mapping, VL arbitration, partition keys, and link state exposure all route through this file.

Risks and subtle points visible in this chunk:
- Many operations are timing-sensitive polling loops with hardcoded waits (`udelay`, `msleep`, `usleep_range`, jiffies timeouts). Failure modes are mostly “log and continue” or force offline; this is robust operationally but hard to reason about in tests.
- `do_8051_command()` can reset/restart the entire DC block after timeout. Any caller effectively depends on global firmware liveness, not just command success.
- `lcb_cache[]` is file-static and not per-device. In a multi-device/multi-port setting that is easy to misread; visible code updates it from the current device before use, but the storage itself is shared across all callers in this translation unit.
- `set_buffer_control()` performs a staged live credit reconfiguration with status polling; ordering matters to avoid stranded packets/credit loss.
- `hfi1_rcvctrl()` has a large number of orthogonal flags and side effects. Call ordering matters, especially around enable/disable, tail-update dummy addresses, and post-enable timeout programming.
- `init_chip()` writes `write_csr(dd, RCV_CTXT_CTRL, 0)` inside a loop that appears intended to target per-context state; if `RCV_CTXT_CTRL` is not a direct per-context register alias, this is worth verifying in surrounding code/macros.
- `set_link_state()` enforces a strict host-side state machine and logs “unexpected state transition” rather than recovering silently; callers must already understand allowed transitions.
- Netdev/AIP RSM setup (`hfi1_init_aip_rsm()`) depends on the remaining free RMT entries after QoS/FECN allocation; receive-map-table exhaustion disables features rather than degrading partially.

Study notes:
- Read this file as the control-plane implementation for the hardware state machine, not as packet-processing logic.
- The most important conceptual seams are:
  - interrupt source -> per-context/SDMA handler,
  - host state (`HLS_*`) -> physical/logical chip state,
  - firmware/8051 command channel -> LCB/link access,
  - FM tables -> CSR programming,
  - init/reset path -> “known-safe hardware baseline”.
- For further study, trace these clusters separately:
  - `set_link_state()` and `goto_offline()` for link lifecycle,
  - `do_8051_command()` plus `read/write_lcb_csr()` for firmware mediation,
  - `hfi1_rcvctrl()` plus `update_usrhead()` for receive-context semantics,
  - `init_chip()` and `hfi1_init_dd()` for boot/reset order.
- This chunk is partial; some critical enums/macros/tables (`is_table`, `HLS_*`, `PLS_*`, counter tables, capability macros, resource helpers) are referenced but not defined here, so exact bit meanings should be confirmed in adjacent headers/source before modifying behavior.
