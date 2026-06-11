# Research: sources/bpf-next/drivers/accel/habanalabs/common/mmu/Makefile

Source group: `group-000980-96df33fb4ebc`
Grouped report: `Docs/researches/groups/group-000980-96df33fb4ebc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/Makefile`
- Purpose: build fragment listing the common MMU implementation objects for the HabanaLabs driver.
- Important symbols/config: `HL_COMMON_MMU_FILES := common/mmu/mmu.o common/mmu/mmu_v1.o common/mmu/mmu_v2.o common/mmu/mmu_v2_hr.o`.
- Dependencies: kernel build system consumes this variable from a higher-level Makefile not shown here.
- Integration role: indicates the MMU subsystem is split into a shared core plus versioned backends, with a separate `mmu_v2_hr` variant.
- Risks: no conditional selection appears in this fragment, so feature gating must happen in a parent Makefile/Kconfig; object order suggests `mmu.o` provides shared entrypoints used by versioned files.
- Study notes: useful as a roadmap for further MMU reading; it tells you exactly which source files constitute the common MMU layer in this repository subset.
