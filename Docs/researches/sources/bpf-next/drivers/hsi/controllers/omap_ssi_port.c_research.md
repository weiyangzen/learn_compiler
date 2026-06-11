# Research: sources/bpf-next/drivers/hsi/controllers/omap_ssi_port.c

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/controllers/omap_ssi_port.c`
- Purpose: per-port OMAP SSI implementation handling async HSI transfers, PIO and DMA submission/completion, wake-line IRQs, per-port runtime PM, error recovery, and client-visible port methods.
- Important symbols: `ssi_async()` is the entry point wired into `hsi_port`; `ssi_start_dma()` and `ssi_start_pio()` choose transfer mechanism; `ssi_pio_thread()` handles per-port status interrupts; `ssi_wake_thread()` converts CAWAKE GPIO edges into `HSI_EVENT_START_RX/STOP_RX`; `ssi_setup()`, `ssi_flush()`, `ssi_release()`, `ssi_start_tx()`, `ssi_stop_tx()` are the port operations registered in probe.
- Dependencies/integration: consumes controller-global structures from `omap_ssi.h`, hardware register macros from `omap_ssi_regs.h`, runtime PM, GPIO/pinctrl, and HSI core callbacks/events. Client drivers like `ssi_protocol` interact with this file only through generic HSI APIs.
- Risks: SG support is intentionally incomplete (`msg->sgt.nents > 1` returns `-ENOSYS`), so higher layers must flatten transfers; queue/error cleanup paths manipulate IRQ masks, runtime-PM refs, DMA state, and callback invocation under mixed lock contexts; several wake-test branches are marked as hacks. `ssi_transfer()` retries until success or callback-driven removal, so broken start conditions can churn.
- Study notes: good reading order is `ssi_async()` -> `ssi_start_transfer()` -> `ssi_start_dma`/`ssi_start_pio`, then `ssi_pio_complete()`/`ssi_gdd_complete()` from the core file. Suspend/resume relies on shadow state in `omap_ssi_port`.
