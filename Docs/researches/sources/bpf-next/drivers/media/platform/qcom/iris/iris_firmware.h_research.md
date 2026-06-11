# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_firmware.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_firmware.h`
- Purpose: small firmware-control API for core init/resume/suspend code.
- Important symbols/config: `iris_fw_load()`, `iris_fw_unload()`, `iris_set_hw_state()`.
- Dependencies/integration: consumed by core and HFI power-collapse paths.
- Risks/study notes: none beyond keeping lifecycle ordering consistent with `iris_core.c` / `iris_hfi_common.c`.
