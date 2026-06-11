# Research: sources/bpf-next/drivers/usb/isp1760/isp1760-hcd.c

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/isp1760-hcd.c`
Purpose: host-controller driver for ISP1760/1763, implementing USB HCD operations, PTD scheduling, on-chip payload-memory management, root-hub handling, and interrupt completion.

Important symbols/configuration:
- Core private objects:
  - `struct isp1760_qtd` for packetized transfer fragments
  - `struct isp1760_qh` for per-endpoint queues
  - `struct isp1760_slotinfo` arrays for active ATL/INT PTD slots
- PTD encoding helpers (`TO_DW*`, `FROM_DW*`) model the controller’s proprietary transfer descriptor format.
- Memory access split:
  - ISP1760 uses banked MMIO memory reads/writes
  - ISP1763 uses `HC_DATA` register-based 16-bit accesses
- Scheduling pipeline:
  - `packetize_urb()` splits URBs into QTDs
  - `enqueue_qtds()` allocates chip payload memory and starts PTDs
  - IRQ path `isp1760_irq()` -> `handle_done_ptds()` -> `collect_qtds()` -> `isp1760_urb_done()`
- Root-hub support is implemented in `isp1760_hub_status_data()` / `isp1760_hub_control()`.
- Errata workaround: `errata2_timer` polls stale ATL PTDs if interrupts are missed.

Dependencies/integration:
- Uses `isp1760-core` helpers, register enums from `isp1760-regs.h`, and Linux USB HCD framework via `hc_driver`.
- Registered by `isp1760_hcd_register()` and exposed as `isp1760-hcd`.

Risks:
- Very stateful scheduler: PTD slots, chip memory blocks, QTD status transitions, and TT-buffer cleanup must stay consistent.
- Isochronous transfers are explicitly unsupported.
- There is substantial chip-specific behavior divergence for ISP1763 versus ISP1760.
- Global `errata2_timer_hcd` / timer storage implies one active timer context, which is worth checking if multiple controllers are ever expected.

Study notes:
- Start with the lifecycle `isp1760_hc_setup()` -> `isp1760_run()` -> `urb_enqueue/dequeue` -> IRQ completion.
- The most important internal invariants are QTD state transitions and `qh->slot` ownership.
- `PTD_STATE_QTD_RELOAD` is the special retry path for ATL transfers.
