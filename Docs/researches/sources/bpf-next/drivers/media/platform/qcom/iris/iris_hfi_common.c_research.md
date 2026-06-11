# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_common.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_common.c`
- Purpose: HFI-generation-neutral helpers for colorspace translation, core init command sequencing, IRQ handling, and runtime PM suspend/resume around firmware power collapse.
- Important symbols/config: `iris_hfi_get_v4l2_*()` translators, `iris_hfi_core_init()` (`sys_init` -> `sys_image_version` -> `sys_interframe_powercollapse`), threaded IRQ pair `iris_hfi_isr()` / `iris_hfi_isr_handler()`, and PM hooks `iris_hfi_pm_suspend()` / `iris_hfi_pm_resume()`.
- Dependencies/integration: uses VPU interrupt/watchdog/power helpers plus firmware remote-state control.
- Risks/study notes: the primaries mapping for `V4L2_COLORSPACE_DCI_P3` is reversed-looking in `iris_hfi_get_v4l2_color_primaries()` and worth double-checking against the gen2 encoder-side mapping; PM resume returns `-EBUSY` for any failure, hiding underlying cause.
