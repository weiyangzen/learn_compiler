# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/system_global.h

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/system_global.h`
Purpose: master hardware-topology header for AtomISP. It defines bus-width constants, burst limits/workarounds, memory counts, and many device/port/channel enums (`DDR0_ID`, `SP0_ID`, `GDC0_ID`, `MIPI_PORT*`, ISYS2401 IDs, etc.).

Integration role: common ABI/configuration foundation for both host and SP-side code; array sizes and register-base tables elsewhere key off these enum terminators. Dependencies include `hive_isp_css_defs.h`, type support, and deprecated `hive_types.h`.

Risks/study notes: this file is high fan-out and ABI-sensitive; enum order/values and `IA_CSS_NUM_MEMORIES` are contract material, and mixed 2400/2401 content increases accidental cross-generation misuse risk.
