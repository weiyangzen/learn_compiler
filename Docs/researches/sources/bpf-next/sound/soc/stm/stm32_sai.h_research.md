# Research: sources/bpf-next/sound/soc/stm/stm32_sai.h

Source group: `group-004395-b9ef5f9504aa`
Grouped report: `Docs/researches/groups/group-004395-b9ef5f9504aa_research.md`

## `sources/bpf-next/sound/soc/stm/stm32_sai.h`
Purpose: shared register/bitfield header for the STM32 SAI ASoC driver family. It defines the MMIO layout, protocol/control bit encodings, hardware version markers, and the core per-instance data structures consumed by the parent SAI driver and sub-block driver.

Important symbols/configuration: `STM_SAI_*_REGX` offsets model the per-subblock register bank; `SAI_XCR1_*`, `SAI_XCR2_*`, `SAI_XFRCR_*`, `SAI_XSLOTR_*`, and IRQ/status masks encode the CR1/CR2/frame/slot/interrupt programming model. `STM_SAI_STM32F4` vs `STM_SAI_STM32H7` gates version-specific behavior such as `MCKDIV` width. `STM_SAI_HAS_SPDIF_PDM()` and `STM_SAI_IS_F4()` are the main capability helpers. `struct stm32_sai_conf` holds SoC-specific clock/capability hooks; `struct stm32_sai_data` is the shared runtime object for one SAI instance.

Dependencies: relies on Linux bitfield helpers (`GENMASK`, `FIELD_GET`, `BIT`), platform device/clock/device-tree types from transitive kernel headers, and on out-of-header code to populate `pdata`, `conf`, and `set_sync`.

Integration role: this is the ABI between the STM32 SAI parent device code and sub-block implementation. Almost every register access and capability decision in `stm32_sai_sub.c` is parameterized by these macros and structs.

Risks: heavy macro usage means version mismatches are easy to encode incorrectly; `SAI_XCR1_MCKDIV_MASK(x)`/`WIDTH(x)` depend on callers passing a version marker, not a width. The header also exposes raw MMIO semantics directly, so silent misuse in callers is possible.

Study notes: treat this as the hardware contract first. The most important concepts are clocking (`MCKDIV`, `NODIV`, `OSR`, `MCKEN`), synchronization (`SYNCEN`, GCR sync in/out), slot framing (`FRCR`/`SLOTR`), and feature gating by SoC version/capabilities.
