# Research: sources/bpf-next/drivers/remoteproc/ti_k3_dsp_remoteproc.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/ti_k3_dsp_remoteproc.c`
- TI K3 DSP platform driver layered on `ti_k3_common`, with DSP-specific boot-address programming through TI-SCI processor config before releasing reset.
- Important symbols: `k3_dsp_rproc_start()` validates `rproc->bootaddr` against `boot_align_addr` and calls `ti_sci_proc_set_config()`, then defers to `k3_rproc_start()`. Match data defines C66/C71/C7xv internal memories and required alignment.
- Dependencies: TI-SCI, K3 common helpers, reserved memory, reset, mailbox, and firmware-name from DT.
- Integration role: configures each DSP instance for either full remoteproc boot or IPC-only detached mode based on `ti_sci->is_on()`, then registers with the remoteproc core using `devm_rproc_add()`.
- Risks: recovery is explicitly disabled (`rproc->recovery_disabled = true`), so crash reporting will not auto-restart; IPC-only mode depends on boot firmware placing a usable resource table at the expected reserved-memory base.
- Study notes: the main per-DSP customization is the internal RAM map plus boot-vector alignment; almost everything else is inherited from `ti_k3_common`.
