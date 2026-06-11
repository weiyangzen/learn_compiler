# Research: sources/bpf-next/drivers/remoteproc/keystone_remoteproc.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/keystone_remoteproc.c`
- Purpose: TI Keystone DSP remoteproc driver with reset/boot-address programming via syscon, IRQ-based vring and exception handling, GPIO-based kicks, and explicit mapping of on-chip SRAM banks.
- Important symbols/config: `struct keystone_rproc` owns internal memory descriptors, reset/syscon/IRQs/GPIO; `keystone_rproc_dsp_boot()` validates 1KB boot alignment and writes `boot_offset`; `keystone_rproc_da_to_va()` supports both DSP-local and SoC bus addresses using `KEYSTONE_RPROC_LOCAL_ADDRESS_MASK`.
- Dependencies/integration: DT must provide alias `rproc`, named memory რეს `"l2sram"`, `"l1pram"`, `"l1dram"`, `ti,syscon-dev` phandle+arg, `"vring"` and `"exception"` IRQs, optional `"kick"` GPIO, and optionally reserved CMA memory.
- Risks/study notes: driver assumes exactly three internal memory resources and exactly two vrings in workqueue handler; it zeroes SRAM at probe time; `kick_gpio` only sets high and never clears here, so hardware must treat it as pulse/level-safe externally.
