# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_venus_io.h

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_venus_io.h`
- Purpose: register map and bit definitions for Venus VBIF/CPU/wrapper/TZ/AON blocks across hardware generations.
- Important symbols: base addresses (`VBIF_BASE`, `CPU_CS_BASE[_V6]`, `WRAPPER_BASE[_V6]`, `WRAPPER_TZ_BASE_V6`, `AON_BASE_V6`), interrupt bits, power-status/control registers, AXI halt controls, queue-table registers, and timeout constants.
- Dependencies: expects `BIT()` and standard integer macros from kernel headers included by consumers.
- Integration role: shared hardware ABI for low-level bring-up, interrupt acknowledge, idle detection, reset/power sequencing, and suspend in `hfi_venus.c` and PM code.
- Risks and study notes: register naming is version-multiplexed in one file; callers must select the right branch by hardware macro. Typos are ABI bugs, and some names reflect legacy quirks (`WRAPPER_INTR_MASK_A2HWD_BASK`).
