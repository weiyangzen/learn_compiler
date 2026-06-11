# Research: sources/bpf-next/drivers/usb/musb/musb_core.c

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_core.c`
- Purpose: Main MUSB core driver: mode switching, FIFO/endpoint configuration, interrupt dispatch, DMA hookup, runtime PM/session tracking, sysfs controls, suspend/resume, and platform-driver lifecycle.
- Important symbols:
  - Core init/config: `musb_core_init()`, `ep_config_from_table()`, `ep_config_from_hw()`, `fifo_setup()`.
  - Mode helpers: `musb_set_host()`, `musb_set_peripheral()`.
  - IRQ flow: `musb_interrupt()`, `musb_stage0_irq()`, per-event handlers for resume/session/vbus/suspend/connect/disconnect/reset.
  - Lifecycle: `musb_start()`, `musb_stop()`, `musb_init_controller()`, `musb_probe/remove()`.
  - PM/runtime: `musb_pm_runtime_check_session()`, `musb_irq_work()`, suspend/resume/runtime_suspend/runtime_resume.
  - Sysfs attrs: `mode`, `vbus`, `srp`.
- Dependencies/integration:
  - Central consumer of `musb_platform_ops`, `musb_dma.h`, `musb_host`, `musb_gadget`, tracepoints, and optional PHY ULPI I/O ops.
  - Exports many symbols for platform glue and DMA backends.
- Risks:
  - Large state machine with platform callbacks, timers, and PM interactions; correctness depends on subtle sequencing.
  - Global function pointers `musb_readb/writeb/...` and DMA create/destroy hooks are process-wide, not per-instance.
  - `musb_phy_callback` is also global; multi-instance behavior could be fragile.
  - FIFO mode/module param and dynamic endpoint config are easy to misconfigure.
- Study notes:
  - PM/runtime session tracking includes explicit quirks for suspicious `DEVCTL` states.
  - Babble recovery may re-run FIFO configuration because endpoint config can be lost.
  - Child glue drivers largely exist to feed this file a correct `musb_platform_ops` and resources bundle.
