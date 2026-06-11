# Research: sources/bpf-next/drivers/ntb/hw/idt/Kconfig

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/hw/idt/Kconfig`
Kconfig entry for the IDT PCIe-switch NTB backend, with extensive hardware-preinitialization guidance.

Important symbols/configuration:
- `NTB_IDT`: tristate, depends on `PCI`, selects `HWMON`.

Dependencies/integration:
- Enables `ntb_hw_idt.o` when selected.
- Help text makes clear the hardware must already be partitioned/BAR-configured by EEPROM or BIOS before Linux enumeration.

Risks:
- The backend depends on out-of-band switch setup; misconfigured EEPROM/BIOS would prevent correct operation even if the driver builds.

Study notes:
- The help text is unusually substantive and documents real deployment prerequisites, especially BAR aperture and partition activation expectations.
