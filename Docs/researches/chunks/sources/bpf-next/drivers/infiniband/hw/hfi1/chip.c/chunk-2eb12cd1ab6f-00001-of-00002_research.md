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
