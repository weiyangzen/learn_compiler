## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/cmd.h`
- Purpose: shared command/response definitions for the MIPI I3C HCI driver, independent of descriptor version.
- Important symbols: `CMD_0_TOC`/`CMD_0_ROC`/`CMD_0_ATTR`/`CMD_0_TID` are the common word-0 bits later patched by core code; `RESP_STATUS()`, `RESP_TID()`, `RESP_DATA_LENGTH()` decode completion entries.
- Interfaces: `enum hci_resp_err` defines controller-visible response codes; `struct hci_cmd_ops` is the versioned command-preparation vtable used by `core.c`; `hci_get_tid()` generates 4-bit transaction IDs from `hci->next_cmd_tid`.
- Dependencies/integration: relies on `W*_MASK/W*_BIT_` from `hci.h` and Linux `FIELD_GET`; `core.c` uses the common `CMD_0_*` flags regardless of v1/v2 formatter.
- Risks/study notes: TID space is only 4 bits and wraps aggressively; several error enum values intentionally alias each other depending on transfer type, so call sites must interpret status in context.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/cmd_v1.c`
- Purpose: builds HCI v1.0/v1.1 command descriptors and implements v1-style DAA.
- Important symbols: descriptor field macros for Address Assignment / Immediate / Regular / Combo / Internal Control commands; `enum hci_cmd_mode`; `mipi_i3c_hci_cmd_v1`.
- Core logic: `hci_cmd_v1_prep_ccc()`, `hci_cmd_v1_prep_i3c_xfer()`, and `hci_cmd_v1_prep_i2c_xfer()` choose immediate descriptors for short writes (`<=4` bytes) and regular descriptors otherwise; `fill_data_bytes()` inlines payload bytes into descriptor word 1 and nulls `xfer->data`.
- Dependencies/integration: depends heavily on DAT v1 (`mipi_i3c_hci_dat_v1`) because v1 commands address devices by DAT index, not wire address; DAA also reads DCT entry 0 through `i3c_hci_dct_get_val()`.
- DAA path: `hci_cmd_v1_daa()` allocates a temporary DAT slot, assigns one address at a time with ENTDAA, reads back PID/BCR/DCR from DCT, frees the temporary slot, then registers the device through the I3C core.
- Risks/study notes: comments admit the DAA flow is simplistic and temporary-entry based; broadcast/raw CCCs are rejected with `WARN_ON(raw)`; bus-rate-to-mode mapping is hard-coded thresholds rather than discovered from capabilities.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/cmd_v2.c`
- Purpose: builds HCI v2.0 unified command descriptors and v2-style DAA; code explicitly notes the spec is still in flux.
- Important symbols: unified transfer macros `CMD_U*`, address assignment macros `CMD_A*`, rate selectors from `xfer_mode_rate.h`, exported ops `mipi_i3c_hci_cmd_v2`.
- Core logic: `hci_cmd_v2_prep_private_xfer()` emits unified descriptors and inlines up to 5 write bytes in IDB fields; `hci_cmd_v2_prep_ccc()` handles raw/direct CCC framing differences by optionally treating a direct CCC as a private transfer.
- Dependencies/integration: unlike v1, private transfers use on-wire device addresses (`dev->info.dyn_addr` or `dev->addr`) rather than DAT indices; rate fields are derived from live bus speeds with `get_i3c_rate_idx()` / `get_i2c_rate_idx()`.
- DAA path: `hci_cmd_v2_daa()` runs two transfers per discovered target, first to read 8 bytes of identity, second to assign the dynamic address; PID/BCR/DCR are extracted directly from the returned buffer rather than a DCT table.
- Risks/study notes: the raw-CCC path is subtle because `IDB_COUNT` sometimes includes the CCC opcode byte and sometimes not; rate/mode indices are assumed valid fixed indices and there is no verification against parsed extended-capability tables.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/core.c`
- Purpose: main HCI platform driver and bridge to `struct i3c_master_controller_ops`.
- Important symbols/config: register definitions for HCI core space; `i3c_hci_ops`; PM entry points `i3c_hci_rpm_suspend()` / `i3c_hci_rpm_resume()`; probe/remove and OF/ACPI/platform ID tables.
- Core flow: `i3c_hci_init()` reads version/capabilities, maps DAT/DCT/RHS/PIO/EXTCAPS sections, parses extended caps, selects command formatter (`CMD_SIZE` -> v1/v2), applies quirks, then resets and selects DMA or PIO I/O backend.
- Transfer integration: `i3c_hci_send_ccc_cmd()`, `i3c_hci_i3c_xfers()`, `i3c_hci_i2c_xfers()` allocate `hci_xfer` arrays, delegate descriptor construction to `hci->cmd`, set ROC/TOC, submit through `i3c_hci_process_xfer()`, and translate HCI responses back into I3C core results.
- Device-table integration: attach/detach paths allocate per-device private data, and for v1 also allocate/free DAT entries and program static/dynamic addresses plus IBI-related DAT flags.
- Risks/study notes: `i3c_hci_rpm_resume()` unconditionally calls `mipi_i3c_hci_dat_v1.restore(hci)`, so correct behavior depends on that routine tolerating uninitialized state on non-v1 hardware; timeout handling treats a dequeue failure as hard timeout but a successful dequeue after timeout as success; shared-IRQ handling is careful via `irq_inactive`.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dat.h`
- Purpose: shared DAT abstraction for HCI implementations that need software-managed Device Address Table entries.
- Important symbols: global DAT flags `DAT_0_I2C_DEVICE`, `DAT_0_SIR_REJECT`, `DAT_0_IBI_PAYLOAD`; vtable `struct hci_dat_ops`.
- Integration role: `core.c`, v1 command builders, and IBI enable/disable paths call this interface to allocate entries, program addresses, and restore table contents after reset.
- Study notes: only `mipi_i3c_hci_dat_v1` is declared, so the abstraction exists but current visible support is v1-specific.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dat_v1.c`
- Purpose: software shadow plus MMIO programming for v1 8-byte DAT entries.
- Important symbols: DAT field macros (`DAT_0_DYNAMIC_ADDRESS`, `DAT_0_STATIC_ADDRESS`, reject bits, parity bit); shadow helpers `hci_dat_w0_write()` / `hci_dat_w1_write()`.
- Core logic: `hci_dat_v1_init()` validates DAT presence/entry size, allocates a shadow array and occupancy bitmap, and clears hardware entries; `alloc_entry()` finds the first zero bit and initializes default reject flags.
- Integration: `set_dynamic_addr()` stores address plus parity encoding; `set_static_addr()`, `set_flags()`, `clear_flags()`, `get_index()`, and `restore()` are used by command prep, IBI setup, and resume.
- Risks/study notes: `get_index()` searches only `DAT_0_DYNAMIC_ADDRESS`, so it is for I3C dynamic-address lookups, not general static/I2C cases; restore writes the full shadow blindly and assumes hardware layout still matches.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dct.h`
- Purpose: tiny interface for reading DCT contents.
- Important symbol: `i3c_hci_dct_get_val()` returns PID/DCR/BCR for a DCT slot.
- Integration role: only the v1 DAA path visibly depends on it.
- Study notes: the minimal API suggests DCT is read-only here and not software-managed like DAT.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dct_v1.c`
- Purpose: reads one v1 DCT entry from MMIO and decodes identity fields.
- Core logic: reads four 32-bit words from `hci->DCT_regs + dct_idx * 16`, then reconstructs 48-bit PID plus DCR/BCR using `W1_MASK`/`W2_MASK`.
- Dependencies/integration: depends on `hci.h` bit macros and is used by `cmd_v1.c` after ENTDAA to identify the newly assigned device.
- Risks/study notes: no bounds checking on `dct_idx`; the PID reconstruction is compact and worth checking carefully when debugging endianness or spec-layout mismatches.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dma.c`
- Purpose: DMA/ring-header backend for HCI transfers and IBI handling.
- Important symbols/config: software ring sizing constants; RHS/RH register definitions; `struct hci_rh_data`, `struct hci_rings_data`; exported ops `mipi_i3c_hci_dma`.
- Core logic: `hci_dma_init()` discovers available ring headers, allocates coherent command/response/IBI status rings plus mapped IBI data buffers, registers cleanup, then enables rings via `hci_dma_init_rings()`. `hci_dma_queue_xfer()` writes descriptors and DMA addresses into ring memory and advances enqueue pointers.
- Completion/error flow: `hci_dma_xfer_done()` consumes response ring entries, unmaps DMA, verifies TID, fills `xfer->response`, and completes waiting transfers; `hci_dma_dequeue_xfer()` aborts the ring, patches queued descriptors into no-ops, restarts the ring, and is reused by `handle_error()`.
- IBI integration: request/free/recycle routines use generic IBI pools; `hci_dma_process_ibi()` reconstructs possibly wrapped IBI payloads from chunk rings and queues them into the core.
- Risks/study notes: ring memory arithmetic uses `void *` plus byte counts, a common kernel style but easy to misread; dequeue/abort recovery is intentionally blunt; code assumes one transfer ring (`ring 0`) even if more are available; IBI payload handling copies rather than zero-copy because chunk lifetime/order is not stable.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/ext_caps.c`
- Purpose: parser for HCI extended capability blocks, including vendor-specific extensions.
- Important symbols: `CAP_HEADER_LENGTH`, `CAP_HEADER_ID`; parser tables `ext_capabilities[]` and `vendor_ext_caps[]`; `i3c_hci_parse_ext_caps()`.
- Core logic: iterates linearly through the extended-capability area, validates block length against a fixed end pointer, dispatches standard IDs to small parser helpers, and dispatches `0xc0..0xcf` to vendor handlers keyed by `hci->vendor_mipi_id`.
- Integration: hardware ID parsing stores vendor IDs and enables quirks such as `HCI_QUIRK_RAW_CCC` for NXP; transfer-mode/rate capabilities are currently logged but not used to drive command selection; auto-command/debug register bases are cached for later code.
- Risks/study notes: the scan limit is an arbitrary `0x1000` window; most capabilities are informational stubs; the NXP vendor handler writes `0xdeadbeef` to a register as an FPGA reset side effect, so parsing is not purely passive on that platform.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/ext_caps.h`
- Purpose: shared definitions for extended-capability parsing.
- Important symbols: `MIPI_VENDOR_NXP` constant and parser declaration `i3c_hci_parse_ext_caps()`.
- Integration role: included by `core.c` and `ext_caps.c`; the vendor ID constant drives the NXP quirk path.
- Study notes: intentionally minimal header, with almost all decoding kept private to `ext_caps.c`.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/hci.h`
- Purpose: central private header for the HCI driver family.
- Important symbols: `W0_MASK`..`W3_MASK` and bit helpers for descriptor layout; register access macros `reg_read/write/set/clear`; core structs `i3c_hci`, `hci_xfer`, `hci_io_ops`, `i3c_hci_dev_data`.
- Integration role: binds the whole subsystem together. `i3c_hci` stores MMIO section bases, backend vtables, shadow DAT state, version/capability info, quirks, and synchronization objects. `hci_xfer` is the cross-backend transfer object shared by core, PIO, DMA, and command formatters.
- ABI/config relevance: quirk bits (`HCI_QUIRK_*`) steer backend selection, PM behavior, AMD tuning, and raw CCC handling; exported helpers like `i3c_hci_process_xfer()` are the common execution path.
- Risks/study notes: `hci_xfer` overlays PIO- and DMA-specific fields in a union, so backend assumptions matter; command descriptor array is fixed at four words to accommodate v2, with v1 using only a prefix.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/hci_quirks.c`
- Purpose: AMD-specific register tuning helpers.
- Important symbols: timing register offsets and constants `AMD_SCL_I3C_OD_TIMING`, `AMD_SCL_I3C_PP_TIMING`; queue threshold register `QUEUE_THLD_CTRL`.
- Integration: `core.c` calls `amd_set_od_pp_timing()` and `amd_set_resp_buf_thld()` when quirk bits are present from ACPI match data.
- Behavior: one helper programs OD/PP timing and max TX hold time; the other forces response buffer threshold bits to zero.
- Risks/study notes: these write raw controller-specific offsets outside the generic HCI register block definitions, so portability depends entirely on quirk gating.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/ibi.h`
- Purpose: shared IBI status bit definitions plus a helper to resolve a dynamic address back to an attached I3C device.
- Important symbols: `IBI_ERROR`, `IBI_LAST_STATUS`, `IBI_CHUNKS`, `IBI_TARGET_ADDR`, `IBI_DATA_LENGTH`; `i3c_hci_addr_to_dev()`.
- Integration role: both DMA and PIO backends parse IBI status using these macros and use the helper to locate the target descriptor.
- Risks/study notes: lookup is linear over attached I3C devices, which is fine for small bus sizes but not indexed.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/mipi-i3c-hci-pci.c`
- Purpose: PCI glue layer that exposes one PCI function as one or more platform/MFD HCI instances, with Intel-specific private initialization and PM coordination.
- Important symbols/config: `struct mipi_i3c_hci_pci_info` describes instance layout; Intel private block offsets (`INTEL_PRIV_OFFSET`, reset/LTR regs); device tables for several Intel SoCs.
- Core logic: probe enables PCI, maps BAR0, allocates one IRQ vector, runs Intel init, then creates child MFD cells whose `platform_data` points each child at a subrange of the shared MMIO mapping. Runtime/system PM can suspend/resume operational child instances explicitly with `i3c_hci_rpm_suspend/resume`.
- Intel integration: `intel_i3c_init()` sets 64-bit DMA mask, resets the controller, exposes PM QoS latency tolerance via LTR registers, and publishes debugfs snapshots of active/idle LTR.
- Risks/study notes: child-instance operational state is inferred by reading `HC_CONTROL_BUS_ENABLE` from each child’s `base_regs`; PM rollback logic resumes/suspends only instances already processed; multi-instance bookkeeping assumes at most `INST_MAX == 2`.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/pio.c`
- Purpose: PIO backend for HCI transfers and IBIs.
- Important symbols/config: PIO register definitions, interrupt/status bit groups (`STAT_*`), `struct hci_pio_data`, `struct hci_pio_ibi_data`, exported ops `mipi_i3c_hci_pio`.
- Core logic: initialization derives FIFO thresholds from hardware-reported sizes, enables status reporting, and starts with only error IRQs armed. Queueing links `hci_xfer` objects into command/data/response lists; the IRQ handler incrementally services TX FIFO, RX FIFO, responses, and IBI data.
- RX/TX handling: TX and RX are word-oriented with explicit trailing-byte handling for endian safety; response processing may perform short-read fixups and even push over-read data forward into the next RX transfer with `hci_pio_push_to_next_rx()`.
- IBI handling: tracks segmented payloads, dynamically tunes IBI threshold interrupts, allocates generic IBI slots per device, drains and drops payloads on errors, and queues completed IBIs into the core.
- Risks/study notes: this is the most stateful part of the driver. Queue/list consistency, partial-word bookkeeping, and forced recovery in `hci_pio_err()` are the main areas to study when debugging corruption or stuck transfers.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/xfer_mode_rate.h`
- Purpose: constants for HCI v2 transfer-mode and transfer-rate tables/encodings.
- Important symbols: fixed mode indices (`XFERMODE_IDX_I3C_SDR`, `XFERMODE_IDX_I2C`), fixed rate IDs (`XFERRATE_I3C_SDR0`..`USER7`, `XFERRATE_I2C_FM`..`USER7`), and table bit definitions (`XFERRATE_MODE_ID`, `XFERRATE_ACTUAL_RATE_KHZ`).
- Integration role: `cmd_v2.c` uses the mode/rate IDs to populate unified descriptors; `ext_caps.c` uses the masks to decode capability tables.
- Study notes: comments make the contract explicit: only some indices/rates are mandatory, while others must be discovered from extended capabilities, though current command code still hard-codes common choices.

## `sources/bpf-next/drivers/i3c/master/renesas-i3c.c`
- Purpose: standalone Renesas I3C master driver, separate from the MIPI HCI stack.
- Important symbols/config: large register map for Renesas hardware; internal transfer/state enums; queue structs `renesas_i3c_xfer` and `renesas_i3c_xferqueue`; per-device slot model based on `DATBAS()` entries.
- Core logic: `renesas_i3c_bus_init()` computes timing register values from clock rate and bus mode, resets hardware, initializes queues/interrupt enables, picks a master dynamic address, and programs timing/REFCK configuration. Transfers are represented as queued `renesas_i3c_xfer` objects completed by multiple ISR roles (`resp`, `rx`, `tx`, `start`, `stop`, `tend`).
- Integration: supports DAA, a whitelist of CCCs, I3C private transfers, and I2C transfers; attach/detach paths manage a small fixed slot table and mirror addresses in `DATBAS` registers.
- PM/build relevance: `suspend_noirq` saves `DATBAS` contents, asserts resets, and disables clocks; resume re-enables clocks/resets, restores address/timing state, and reinitializes hardware.
- Risks/study notes: some code paths reuse a one-command `xfer` inside loops, so understanding ISR-driven state transitions matters more than the nominal command count; DAA/device registration error handling is light; TODO header still lists missing IBI/HotJoin/Target support.

## `sources/bpf-next/drivers/i3c/master/svc-i3c-master.c`
- Purpose: standalone Silvaco/Nuvoton dual-role I3C master driver with runtime PM, IBI, Hot-Join, SDR and limited DDR support.
- Important symbols/config: full register map, hardware quirks (`SVC_I3C_QUIRK_FIFO_EMPTY`, `SVC_I3C_QUIRK_FALSE_SLVSTART`, `SVC_I3C_QUIRK_DAA_CORRUPT`), master private structs `svc_i3c_master`, `svc_i3c_xfer`, `svc_i3c_cmd`.
- Core logic: `svc_i3c_master_bus_init()` derives MCONFIG timing fields from the fast clock and bus mode, sets master dynamic address, and records `mctrl_config`. Transfer execution is serialized through `svc_i3c_master_enqueue_xfer()` and `svc_i3c_master_start_xfer_locked()`, which call `svc_i3c_master_xfer()` per command and use polling plus explicit STOP/FORCE_EXIT sequencing.
- Integration: supports CCCs, DAA, I3C/I2C transfers, IBI pools, Hot-Join, and runtime PM; attach/detach paths manage slot/address tables. IBI handling is unusually rich, including manual ACK/NACK, payload capture, Hot-Join workqueue, and hardware IBI auto-rule programming.
- Risks/study notes: arbitration/IBI interactions are a central theme. Many comments describe hardware corner cases and the driver compensates with retries, repeated starts, polling, and FIFO prefilling. The DAA routine intentionally ignores registration failures for later devices to avoid address duplication on future Hot-Join/DAA cycles.
- Build/PM relevance: OF match data selects quirk sets; runtime suspend saves `MCONFIG` and `MDYNADDR`, disables clocks, and restores them on resume.

## `sources/bpf-next/drivers/idle/Kconfig`
- Purpose: Kconfig entry for the Intel cpuidle driver.
- Important configuration: `config INTEL_IDLE` is a `bool`, depends on `CPU_IDLE`, `X86`, and `CPU_SUP_INTEL`.
- Integration role: enables building `intel_idle` while allowing `acpi_idle` to coexist for unsupported CPUs.
- Study notes: this file is pure build/config metadata, unrelated to the I3C drivers except by repository proximity.

## `sources/bpf-next/drivers/idle/Makefile`
- Purpose: build rules for the `drivers/idle` directory subset shown.
- Important configuration: adds `-DDISABLE_BRANCH_PROFILING` when `CONFIG_TRACE_BRANCH_PROFILING` is set because branch profiling is not `noinstr` safe.
- Integration role: builds `intel_idle.o` when `CONFIG_INTEL_IDLE=y/m`.
- Study notes: small but ABI-relevant in the sense that config and compiler flags change the built driver behavior.
