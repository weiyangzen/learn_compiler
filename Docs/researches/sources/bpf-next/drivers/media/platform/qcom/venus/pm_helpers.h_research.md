# Research: sources/bpf-next/drivers/media/platform/qcom/venus/pm_helpers.h

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/pm_helpers.h`
- Purpose: declares the PM ops vtable and small wrappers used by the rest of the driver.
- Important symbols: `struct venus_pm_ops`, `venus_pm_get()`, and inline helpers `venus_pm_load_scale()`, `venus_pm_acquire_core()`, `venus_pm_release_core()`.
- Dependencies: depends on `struct venus_core`, `struct venus_inst`, and `enum hfi_version`.
- Integration role: lightweight interface layer between codec/core code and the PM backend chosen by HFI version.
- Risks and study notes: wrappers silently no-op if an op pointer is absent, so unsupported functionality can degrade quietly.
