# Research: sources/bpf-next/include/linux/mfd/idtRC38xxx_reg.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/idtRC38xxx_reg.h`
Purpose: register definitions and small helper logic for Renesas/IDT RC38xxx/FC3 timing devices, covering variant-specific register locations, time-sync/TDC/DPLL/refmon blocks, and firmware-script hardware parameter extraction. Important symbols: variant-sensitive `IDTFC3_FW_REG/FIELD` macros, DPLL/TDC/TOD/LPF/refmon constants, enums for LPF mode, TDC mux/mode, DPLL state, firmware version, and frequency encodings, plus `struct idtfc3_hw_param`, packed firmware-record `struct idtfc3_fwrc`, and inline helpers to set default HW params or decode frequency config words. Dependencies/integration: assumes `BIT()`, `GENMASK()`, errno values, and packed struct support from surrounding kernel headers; used by firmware/programming paths as well as runtime clock drivers. Risks/study notes: address/field selection depends on firmware version, so variant handling is central. `idtfc3_set_hw_param()` only accepts a narrow set of encoded frequencies and returns `-EINVAL/-EFAULT` otherwise, which is useful for validating firmware payloads.
