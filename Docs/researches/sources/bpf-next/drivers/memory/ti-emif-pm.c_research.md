# Research: sources/bpf-next/drivers/memory/ti-emif-pm.c

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/ti-emif-pm.c`
- Purpose: TI EMIF power-management helper that allocates SRAM, copies suspend/resume EMIF code and data into it, and exposes function-table hooks for low-level PM paths.
- Important symbols: `struct ti_emif_data` holds SRAM physical/virtual mappings plus `pm_data` and `pm_functions`; `ti_emif_alloc_sram()` acquires separate SRAM pools for code and saved-register data; `ti_emif_push_sram()` copies the assembly blob plus PM data into executable SRAM; exported helpers `ti_emif_copy_pm_function_table()` and `ti_emif_get_mem_type()` let other PM code consume the setup.
- Dependencies: SRAM genalloc API, `linux/ti-emif-sram.h`, local `emif.h`, device-tree SRAM phandles, and the assembly blob symbols from `ti-emif-sram-pm.S`.
- Integration role: bridges normal kernel driver context and SRAM-resident PM code needed while DDR/EMIF state is unstable during suspend/resume.
- Risks: singleton `emif_instance` means only one active EMIF PM instance is supported; resume checks SRAM persistence by comparing the first word against `ti_emif_sram`, which is simple but fragile if SRAM contents coincidentally match; code/data SRAM allocation failure paths are manual.
- Study notes: the key abstraction is that suspend-time callers use virtual SRAM addresses, while resume-time callers use physical SRAM addresses because the MMU is off.
