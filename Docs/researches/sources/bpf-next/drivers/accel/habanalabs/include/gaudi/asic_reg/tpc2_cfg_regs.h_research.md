# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc2_cfg_regs.h

Source group: `group-000998-c9d6daccd300`
Grouped report: `Docs/researches/groups/group-000998-c9d6daccd300_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc2_cfg_regs.h`
- Purpose: auto-generated MMIO address header for the `TPC2_CFG` block, equivalent in shape to `TPC1_CFG` but targeting TPC instance 2.
- Important symbols/configuration: same register families as TPC1 CFG: `KERNEL_TENSOR_[0..15]_*`, `QM_TENSOR_[0..15]_*`, per-dimension TID base/size, `KERNEL_CONFIG`, `KERNEL_ID`, `SRF_[0..31]`, execution/control registers, LUT bases, interrupt control, debug memory, counters, and MBIST.
- Dependencies: preprocessor-only header with no executable logic; intended for inclusion by Gaudi accelerator driver code performing register programming.
- Integration role: provides the instance-specific address map needed to configure and launch work on the second TPC while preserving the same logical programming model as other TPC CFG blocks.
- Risks: structural sameness with `tpc1_cfg_regs.h` makes copy/paste errors plausible if caller code mixes instance-specific macros; split high/low address registers and dense tensor-bank layout still demand careful sequencing.
- Study notes: addresses are consistently shifted relative to TPC1 (`0xE86400` vs `0xE46400` at the first tensor register), which makes cross-instance comparison straightforward. This is a replicated hardware block, not a different interface.
