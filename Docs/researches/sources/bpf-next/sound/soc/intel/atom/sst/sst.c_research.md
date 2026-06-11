# Research: sources/bpf-next/sound/soc/intel/atom/sst/sst.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/sst.c`
- Purpose: Core SST driver context setup, IRQ dispatch, workqueue init, runtime/system PM hooks, and firmware version sysfs exposure.
- Important symbols: `intel_sst_interrupt_mrfld()`, `intel_sst_irq_thread_mrfld()`, `sst_driver_ops()`, `sst_context_init()`, `sst_context_cleanup()`, `intel_sst_runtime_suspend()`, `intel_sst_suspend()`, `intel_sst_resume()`, and `mrfld_ops`.
- Dependencies: Uses low-level helpers from `sst_pvt.c`, IPC helpers from `sst_ipc.c`, loader ops from `sst_loader.c`, and stream reallocation from `sst_stream.c`. Platform-specific capability selection is via `dev_id`.
- Integration role: Owns the lifetime of `struct intel_sst_drv`, installs threaded IRQ handling, requests firmware asynchronously, and coordinates suspend/resume state with stream preservation or reallocation.
- Risks: Suspend/resume is stateful and assumes no running streams at system suspend; runtime suspend and system suspend both move firmware toward reset; many operations rely on `ctx->ops` being platform-correct. `sst_context_init()` requests threaded IRQ before firmware is loaded, which is intentional but increases ordering sensitivity.
- Study notes: The split between top-half IRQ (`busy`/`done` bit handling) and threaded processing is central. The PM code also shows how “streams_lost_on_suspend” changes behavior for Baytrail-class platforms.
