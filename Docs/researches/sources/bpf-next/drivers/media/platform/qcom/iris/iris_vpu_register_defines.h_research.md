# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_register_defines.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_register_defines.h`
- Purpose: register base offsets, register addresses, and bit definitions for Iris VPU wrapper/CPU/AON blocks.
- Important symbols: base offsets (`CPU_BASE_OFFS`, `WRAPPER_BASE_OFFS`, `AON_BASE_OFFS`), interrupt/control registers (`WRAPPER_INTR_STATUS`, `CPU_CS_X2RPMH`, `WRAPPER_IRIS_CPU_NOC_LPI_*`), and handshake bits (`NOC_LPI_STATUS_*`, `REQ_POWER_DOWN_PREP`).
- Dependencies/integration: consumed by common power/boot/interrupt code; these macros encode the memory-mapped hardware contract that `readl()/writel()` operate against.
- Risks/study notes: this file is pure register metadata, so correctness depends entirely on matching the target hardware revision; small semantic comments on handshake bits are useful clues for the polling logic in `iris_vpu_common.c`.
