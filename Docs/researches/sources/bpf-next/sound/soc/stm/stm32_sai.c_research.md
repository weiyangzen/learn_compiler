# Research: sources/bpf-next/sound/soc/stm/stm32_sai.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/stm/stm32_sai.c`
- Purpose: parent/container driver for STM32 SAI instances. It discovers SoC capabilities, manages parent clocks and GCR sync topology, handles parent-level suspend/resume pin state, and populates child OF subdevices.
- Dependencies/integration: depends on `stm32_sai.h` for the rest of the SAI implementation, uses optional x8k/x11k parent clocks, pclk gating for register access, reset control, and `devm_of_platform_populate()` to spawn sub-block drivers.
- Risks/study notes: sync provider/client setup is centralized here via `set_sync`; capability fields may come from hard-coded defaults or hardware config registers depending on SoC; the probe path only acquires `pclk` for non-F4 configurations but later unconditionally toggles `sai->pclk`, so the F4 path relies on external invariants not visible in this subset.
