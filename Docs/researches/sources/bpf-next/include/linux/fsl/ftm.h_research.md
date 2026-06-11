# Research: sources/bpf-next/include/linux/fsl/ftm.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/ftm.h`
Purpose: register map and bit definitions for NXP/Freescale FlexTimer Module.
Key symbols/config: register offsets, control/status/quad-decoder/fault/channel bit macros, `FTM_CSC()` / `FTM_CV()` address calculators, and `FTM_PS_MAX`.
Dependencies/integration: timer/PWM/quadrature decoder drivers program MMIO using these constants.
Risks/study notes: errata note says `PHAFLTREN/PHBFLTREN` are effectively tied low in quadrature mode; code using those bits would be misleading.
