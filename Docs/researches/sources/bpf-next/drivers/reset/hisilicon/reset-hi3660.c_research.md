# Research: sources/bpf-next/drivers/reset/hisilicon/reset-hi3660.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/hisilicon/reset-hi3660.c`
Purpose: Reset controller for Hi3660 using syscon-backed request/status register pairs.

Important symbols/configuration: Reset IDs are composed from `(offset << 8) | bit` via `hi3660_reset_xlate()`; `hi3660_reset_program_hw()` writes assert to `offset`, deassert to `offset + 4`; `reset` is implemented as assert then deassert.

Dependencies/integration: Probe looks up a syscon phandle, with fallback from `hisilicon,rst-syscon` to deprecated `hisi,rst-syscon`; registered at `arch_initcall()` time.

Risks/study notes: There is no bounds validation on phandle arguments beyond DT cell count. Early initcall suggests the controller is needed before typical module/platform probing finishes.
