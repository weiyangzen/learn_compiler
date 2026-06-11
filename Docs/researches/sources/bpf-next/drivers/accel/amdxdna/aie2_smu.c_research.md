# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_smu.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_smu.c`
- Purpose: SMU command transport and DPM programming for AIE2 devices.
- Key symbols/config: `aie2_smu_exec()` issues SMU commands and polls `SMU_RESP_REG`; `npu1_set_dpm()` directly programs MP-NPU and H clock frequencies; `npu4_set_dpm()` programs soft/hard DPM levels and derives TOPS with `NPU4_DPM_TOPS`.
- Dependencies/integration: register access comes from `aie2_pci.h` offsets populated by per-device `amdxdna_dev_priv`; lifecycle hooks are `aie2_smu_init()` and `aie2_smu_fini()`.
- Risks/study notes: `aie2_smu_fini()` unconditionally tries `set_dpm(ndev, 0)` before power-off; `npu1_set_dpm()` computes `curr_tops` with a hardcoded `1028` divisor, so performance reporting is device-specific and opaque here.
