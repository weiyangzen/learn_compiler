# Research: sources/bpf-next/drivers/scsi/isci/host.c

Source group: `group-003213-8d8987deb794`
Grouped report: `Docs/researches/groups/group-003213-8d8987deb794_research.md`

## `sources/bpf-next/drivers/scsi/isci/host.c`
- Purpose: controller-level implementation for `isci`: state machine helpers, interrupt handlers, completion-queue processing, start/stop/reset flows, DMA setup, power-control sequencing, AFE programming, tag allocation, and request submission/completion orchestration.
- Important symbols/configuration: `sci_init_sm()` / `sci_change_state()` implement the generic state machine engine; `sci_controller_*` functions own controller lifecycle; ISR entrypoints are `isci_msix_isr`, `isci_intx_isr`, `isci_error_isr`; completion routing decodes `SCU_COMPLETION_TYPE_*` into task/SDMA/UFI/event handlers; DMA setup uses `dmam_alloc_coherent()` for completion queue, task contexts, remote node contexts, UF buffers, and per-request structs.
- Dependencies: tightly coupled to `host.h`, `isci.h`, register definitions, remote-device/request/phy/port code, libsas task objects, and OEM/option-ROM structures from `probe_roms.h`. Hardware programming uses `smu_registers` and `scu_registers` heavily.
- Integration role: this is the driver’s control plane. `init.c` allocates the host and calls `isci_host_init()`/`isci_host_start()`, while PHY/port/device code calls back into helpers here for link events, remote-node allocation, tag management, and power-control arbitration.
- Risks:
  - Concurrency is subtle: completion processing, timers, and link/device events rely on `scic_lock`, tasklets, and waitqueues; missing lock discipline elsewhere would be high-risk.
  - State sensitivity is strict: many operations reject anything outside `SCIC_READY`/expected states; error paths often just log and transition to `SCIC_FAILED`.
  - Hardware workarounds are embedded in comments and magic writes (`interrupt_mask` toggling, AFE sequences, CQ cycle handling), so regressions are easy if refactored casually.
  - `sci_controller_complete_io()` explicitly returns failure for `SCIC_STOPPING`, indicating unfinished stop-path behavior in this file.
- Study notes: read in this order: state machine table, `isci_host_init()`, `sci_controller_initialize()`, `sci_controller_start()`, ISR/completion path, then tag/remote-node helpers. The dynamic interrupt-coalescing write in `isci_host_completion_routine()` depends on outstanding TCI count minus dummy port workarounds.
