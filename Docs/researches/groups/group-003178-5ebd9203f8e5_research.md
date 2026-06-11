## `sources/bpf-next/drivers/scsi/arcmsr/arcmsr_hba.c`
Main Linux SCSI HBA driver for Areca ARC11xx/12xx/16xx/18xx RAID controllers. It owns PCI probe/remove, DMA setup, firmware handshake, queueing, interrupt handling, control-message transport, and SCSI error recovery for six hardware families (`ACB_ADAPTER_TYPE_A`..`F`).

Important symbols/configuration:
- Module params tune runtime behavior: `msix_enable`, `msi_enable`, `host_can_queue`, `cmd_per_lun`, `dma_mask_64`, `set_date_time`, `cmd_timeout`.
- `arcmsr_scsi_host_template` wires the driver into the SCSI midlayer; `arcmsr_device_id_table` maps PCI IDs to adapter families.
- Per-family register/doorbell specializations dominate the file: `arcmsr_hba*_get_config`, `*_flush_cache`, `*_postqueue_isr`, `*_handle_isr`, `*_wait_msgint_ready`, `*_start/stop_bgrb`.
- Core common paths are `arcmsr_probe`, `arcmsr_iop_init`, `arcmsr_build_ccb`, `arcmsr_post_ccb`, `arcmsr_interrupt`, `arcmsr_abort`, `arcmsr_bus_reset`, and `arcmsr_iop_message_xfer`.

Dependencies and integration role:
- Depends heavily on Linux PCI, DMA API, timers/workqueues, interrupt APIs, and the SCSI core (`Scsi_Host`, `scsi_cmnd`, queue depth helpers, EH callbacks).
- Relies on `arcmsr.h` for register layouts, adapter constants, queue structures, and ACB/CCB definitions.
- Integrates firmware-managed request/reply queues with kernel SCSI commands by turning each `scsi_cmnd` into an `ARCMSR_CDB` inside a DMA-coherent `CommandControlBlock`.

Risks:
- Extremely branchy per-adapter logic means fixes must preserve family-specific semantics; type E/F share logic in places but not always layouts.
- Multiple polling/timeouts (`msleep`, `mdelay`, long retry loops) can stall teardown/reset paths and complicate failure diagnosis.
- Concurrency is nontrivial: spinlocks protect CCB/free lists, done/post queues, and ioctl ring buffers; some comments already flag questionable locking (`arcmsr_interrupt(acb); /* FIXME: need spinlock */` in remove path).
- DMA/physical-address handling is subtle: some families use shifted addresses, some require upper-32-bit programming, some reuse or overlay coherent regions.
- Message-buffer transport for virtual commands (`READ_BUFFER`/`WRITE_BUFFER`) has hand-rolled circular-buffer logic and special DWORD access for newer HBAs, making overflow/state bugs plausible.

Study notes:
- Read by lifecycle: `arcmsr_probe` -> `arcmsr_get_firmware_spec` -> `arcmsr_alloc_ccb_pool` -> `arcmsr_iop_init`.
- Then trace normal I/O: `arcmsr_queue_command` -> `arcmsr_build_ccb` -> `arcmsr_post_ccb` -> per-family postqueue ISR -> `arcmsr_report_ccb_state`.
- Separately study management/control plane: firmware config fetch, ioctl-like message queues, periodic `arcmsr_request_device_map`, and EH/reset flows.

## `sources/bpf-next/drivers/scsi/arm/Kconfig`
Kconfig menu for ARM/Acorn-specific SCSI drivers. It exposes build-time switches for individual expansion-card drivers and one feature toggle for synchronous transfers.

Important symbols/configuration:
- Driver options: `SCSI_ACORNSCSI_3`, `SCSI_ARXESCSI`, `SCSI_CUMANA_1`, `SCSI_CUMANA_2`, `SCSI_EESOXSCSI`, `SCSI_POWERTECSCSI`, `SCSI_OAK1`.
- `SCSI_ACORNSCSI_SYNC` is a bool subordinate to `SCSI_ACORNSCSI_3`; it enables SCSI-2 synchronous negotiation in the Acorn driver.
- Some legacy drivers `select SCSI_SPI_ATTRS`, which matters for transport-class exposure.
- A comment explicitly marks some drivers as “not fully supported”.

Dependencies and integration role:
- All entries depend on `ARCH_ACORN && SCSI`, so this directory is architecture-gated.
- This file controls which objects in the sibling `Makefile` are compiled.

Risks:
- Feature behavior differs materially when `SCSI_ACORNSCSI_SYNC` is off; the driver source has conditional protocol handling around it.
- “Not fully supported” is documentation only; no extra guardrails exist in build logic.

Study notes:
- Map each symbol directly to `drivers/scsi/arm/Makefile` to see object composition.
- For `acornscsi.c`, `CONFIG_SCSI_ACORNSCSI_SYNC` changes message negotiation behavior and reporting strings.

## `sources/bpf-next/drivers/scsi/arm/Makefile`
Build recipe for ARM SCSI drivers. It defines multi-object modules and shared object reuse across Acorn-family drivers.

Important symbols/configuration:
- `acornscsi_mod-objs := acornscsi.o acornscsi-io.o` makes the Acorn driver partly C, partly ARM assembly.
- Several drivers share `fas216.o queue.o msgqueue.o`, indicating a common queue/message infrastructure and a shared FAS216 controller implementation.
- `obj-$(CONFIG_...)` entries match the Kconfig symbols one-for-one.

Dependencies and integration role:
- Ties Kconfig choices to concrete objects.
- Shows that `queue.o` and `msgqueue.o` are common infrastructure beyond `acornscsi`.

Risks:
- Assembly object inclusion for `acornscsi` is architecture/toolchain sensitive.
- Shared support objects mean behavioral changes in `queue.o`/`msgqueue.o` would affect multiple ARM SCSI drivers, not just Acorn.

Study notes:
- Useful for scoping: `acornscsi.c` is not standalone; it depends on queue/message helpers and `acornscsi-io.S`.

## `sources/bpf-next/drivers/scsi/arm/acornscsi-io.S`
ARM assembly fast-path for copying between Acorn SCSI card memory window and system memory. It implements two externally visible helpers: `__acornscsi_in` and `__acornscsi_out`.

Important symbols/configuration:
- `LOADREGS` abstracts APCS-32 vs APCS-26 return/load syntax.
- `__acornscsi_in` reads 16/8/4/2-byte chunks from device memory, repacking 16-bit-separated bytes into dense memory words.
- `__acornscsi_out` performs the inverse transformation for writes.
- `bic r0, r0, #3` aligns the MMIO start address down to a 4-byte boundary before block transfers.

Dependencies and integration role:
- Included by `acornscsi.c` data movement helpers `acornscsi_data_read` and `acornscsi_data_write`.
- Depends on ARM ABI details and platform headers (`asm/assembler.h`, `mach/hardware.h`).

Risks:
- ABI dependence (`__APCS_32__`/`__APCS_26__`) and hand-written register choreography make this fragile to refactoring.
- The routines assume a very specific device memory layout where bytes are effectively interleaved inside 32-bit words.
- No bounds checks here; correctness depends entirely on callers.

Study notes:
- Best read alongside `acornscsi_data_read`/`write` in `acornscsi.c`, which explain paging and why these helpers operate on shifted addresses.

## `sources/bpf-next/drivers/scsi/arm/acornscsi.c`
Full Acorn SCSI card driver built around a WD33C93A SBIC plus on-board DMA controller. It implements a detailed software phase machine for selection, message exchange, disconnect/reconnect, DMA-backed data transfer, abort, and host reset.

Important symbols/configuration:
- Debug macros (`DEBUG_*`, `DEBUG`, `NO_WRITE`) materially affect diagnostics and can block writes to chosen targets.
- Synchronous transfer defaults: `SDTR_SIZE`, `SDTR_PERIOD`, `DEFAULT_PERIOD`, plus runtime globals `sdtr_period` and `sdtr_size`.
- Key state-machine functions: `acornscsi_kick`, `acornscsi_sbicintr`, `acornscsi_message`, `acornscsi_sendcommand`, `acornscsi_sendmessage`, `acornscsi_done`.
- DMA paths: `acornscsi_dma_setup`, `acornscsi_dma_intr`, `acornscsi_dma_cleanup`, `acornscsi_dma_adjust`, guarded by `USE_DMAC`.
- Queueing/EH entry points: `acornscsi_queuecmd`, `acornscsi_abort`, `acornscsi_host_reset`.
- Probe/remove path uses Acorn expansion-card APIs (`ecard_request_resources`, `ecardm_iomap`, `ecard_register_driver`).

Dependencies and integration role:
- Depends on `acornscsi.h` for hardware register definitions and `AS_Host`, `msgqueue.h`/`queue.h` for command/message queues, and `arm_scsi.h` for `scsi_pointer` helpers.
- Integrates as a `Scsi_Host` with a custom `scsi_host_template`; this is a classic midlayer-facing low-level driver rather than libsas/libata style.
- Uses both MMIO register programming and custom page-windowed memory access for DMA buffer staging.

Risks:
- The driver is phase-machine heavy and uses raw SSR status codes (`0x1f`, `0x8e`, etc.); maintaining correctness requires preserving these transitions exactly.
- Many paths assume interrupt-disabled or carefully serialized contexts; `acornscsi_kick` explicitly warns that some updates must be atomic w.r.t. IRQ handling.
- `USE_DMAC` is effectively mandatory per comment; PIO-only support is not maintained.
- Error handling is pragmatic rather than minimal: unexpected phases often fall back to ABORT, and reset drains disconnected queues without explicit command completion shown here.
- Some legacy constructs are intentionally tolerated, e.g. `BELT_AND_BRACES` buffer-length fixup in `arm_scsi.h` and extensive printk-based debugging.

Study notes:
- Read in layers: hardware access/reset helpers first, then DMA helpers, then message/command functions, then `acornscsi_sbicintr`, which is the real control-flow hub.
- The reconnect/disconnect logic is central to understanding why commands live in `issue`, `disconnected`, `SCpnt`, and `origSCpnt`.
- The `/proc`/`show_info` path is useful because it exposes what the driver itself considers important state: queue stats, recent phases, sync/tagging status.

## `sources/bpf-next/drivers/scsi/arm/acornscsi.h`
Primary hardware/driver header for AcornSCSI. It defines SBIC and DMAC register constants, driver-local enums, debug/status logging helpers, and the `AS_Host` per-adapter state container.

Important symbols/configuration:
- Register maps for WD33C93A (`SBIC_*`, `CMND_*`, `ASR_*`) and DMA controller (`DMAC_*`, `MODECON_*`, `MASK_*`).
- Driver-state enums: `phase_t`, `intr_ret_t`, `dmadir_t`, `syncxfer_t`, `cmdtype_t`, `datadir_t`.
- `ADD_STATUS` macro records per-target/per-host recent phase/SSR history.
- `AS_Host` holds current command pointers, reconnect metadata, queues, per-device sync/disconnect policy, DMA staging state, page-register tracking, and debug/status history.

Dependencies and integration role:
- Pulled into `acornscsi.c`; also includes `queue.h` and `msgqueue.h`, so it is the structural bridge between hardware control and generic queue/message helpers.
- `AS_Host` is allocated as `Scsi_Host` private data via `scsi_host_alloc`.

Risks:
- Bitfields and nested structs encode driver invariants compactly; misuse can desynchronize queue/DMA/phase state.
- `busyluns` is a bitmap sized by expression rather than a named constant, so callers must use the same target/lun encoding convention consistently.

Study notes:
- Keep this open while reading `acornscsi.c`; most “magic” values there come from this header.
- The `phase_t` enum is especially important because the interrupt handler branches almost entirely on it.

## `sources/bpf-next/drivers/scsi/arm/arm_scsi.h`
Small ARM SCSI helper header that wraps `struct scsi_pointer` handling and SG traversal for older ARM SCSI LLDDs.

Important symbols/configuration:
- `struct arm_cmd_priv` extends each `scsi_cmnd` with private `scsi_pointer` state; `acornscsi_template.cmd_size` allocates this.
- `arm_scsi_pointer()` retrieves that per-command state.
- Helpers: `copy_SCp_to_sg`, `next_SCp`, `get_next_SCp_byte`, `put_next_SCp_byte`, `init_SCp`.
- `BELT_AND_BRACES` enables extra runtime checking that recomputes total SG length and warns/fixes if `scsi_bufflen()` disagrees.

Dependencies and integration role:
- Used by `acornscsi.c` to snapshot/restore transfer state across disconnects and reconnects.
- Depends on Linux SG APIs and `scsi_cmd_priv()` allocation semantics.

Risks:
- Comments admit this area is legacy and imperfect; `copy_SCp_to_sg` still has a `BUG_ON`.
- `init_SCp` mutates `phase` to a length value, reflecting old `scsi_pointer` usage patterns that are easy to misread.
- The “naive fixup” for mismatched buffer lengths can mask upstream issues.

Study notes:
- This header explains how `acornscsi` can save and restore partial transfer state across disconnects without re-deriving SG position.
- Read `init_SCp` before following any `host->scsi.SCp` updates in the main driver.
