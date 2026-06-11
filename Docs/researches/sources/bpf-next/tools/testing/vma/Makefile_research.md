# Research: sources/bpf-next/tools/testing/vma/Makefile

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/vma/Makefile`
Purpose: build file for the userspace VMA test binary. Important symbols/config: includes `../shared/shared.mk`, links `main.o shared.o maple-shim.o` plus shared objects into target `vma`, and sets `NUM_VMA_FLAG_BITS=128`, `NUM_MM_FLAG_BITS=128`. Dependencies/integration: directly references kernel `mm/vma*.c` and local test sources in dependency lists. Risks/study notes: 128-bit flag settings are a deliberate stress point for the newer `vma_flags_t/mm_flags_t` bitmap representation.
