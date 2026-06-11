# Research: sources/bpf-next/arch/mips/generic/Kconfig

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/Kconfig`
Purpose: Kconfig for the generic MIPS kernel, legacy board fallback, DT/FIT bundling, and several board families. Key configuration: `LEGACY_BOARDS`, `YAMON_DT_SHIM`, legacy board toggles, builtin FIT FDT selectors, and generic board-family booleans like `BOARD_INGENIC` / `VIRT_BOARD_RANCHU`. Integration: drives which board descriptors and bundled DTBs are present in `arch/mips/generic`. Study note: this file defines the policy split between UHI/FDT boot and legacy detection.
