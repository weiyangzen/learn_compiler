# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-cannonlake.c

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-cannonlake.c`
- Purpose: Cannon Lake PCH SoC description for both H and LP variants, again mostly data for the generic Intel pinctrl core.
- Important symbols/config: `CNL_LP_*`/`CNL_H_*` register offsets, pin tables `cnlh_pins[]` and `cnllp_pins[]`, function groups for SPI/UART/I2C, and community partitions using `INTEL_GPP` with some `INTEL_GPIO_BASE_NOMAP` groups for non-GPIO-only blocks like SPI/JTAG/HVCMOS.
- Dependencies/integration: bound via ACPI HIDs `"INT3450"` and `"INT34BB"` and probed by `intel_pinctrl_probe_by_hid`; all register semantics are assumed by the generic `pinctrl-intel` core through the community descriptors.
- Risks: LP variant includes mixed-mode groups with per-pin mode arrays (`cnllp_spi0_modes`, etc.), so mode correctness is less trivial than simple uniform-group files; errors here would affect only certain pins within a function.
- Study notes: this file is a good example of how Intel’s generic core consumes three layers of description: flat pin list, functional grouping, and community/GPP register topology.
