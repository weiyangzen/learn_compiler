# Research: sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-dev.c

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-dev.c`
- Purpose: core device-management file for the RZ/V2H(P) IVC block: resource acquisition, runtime PM, global register setup, IRQ handling, and platform-driver glue.
- Important symbols: `rzv2h_ivc_get_hardware_resources()` bulk-acquires three clocks and matching optional shared resets; `rzv2h_ivc_global_config()` forces single-exposure, single-context SW/HW mode and enables frame-end interrupt; ISR uses `ivc->vvalid_ifp` as a two-stage interrupt countdown.
- Dependencies/integration: depends on declarations in `rzv2h-ivc.h` and unseen helpers such as `rzv2h_ivc_buffer_done()`, `rzv2h_ivc_transfer_buffer()`, `rzv2h_ivc_initialise_subdevice()`, and video teardown helpers; runtime PM requests/frees IRQ in resume/suspend rather than at probe time.
- Risks: interrupt semantics are stateful and assume exactly two events per frame transfer; runtime suspend asserts resets before freeing IRQ, so sequencing bugs could be painful; removal only calls subdevice/video deinit, with PM disable handled indirectly.
- Study notes: the visible logic is about hardware lifecycle, not queue policy. Read this as the control-plane companion to unseen subdevice/video data-plane files.
