# Research: sources/bpf-next/drivers/i2c/busses/i2c-designware-pcidrv.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-pcidrv.c`
- Purpose: PCI frontend for DW I2C, including legacy per-platform timing presets and special AMD dGPU handling.
- Important symbols/configuration: `dw_pci_controller` table selects bus number policy, static HCNT/LCNT/SDA hold presets, and optional clock callbacks; `navi_amd_setup()` forces `MODEL_AMD_NAVI_GPU | ACCESS_POLLING`; PCI IDs cover Intel Medfield/Merrifield/Baytrail/Haswell/Cherrytrail/Elkhart Lake and AMD NAVI devices.
- Dependencies: PCI managed resource APIs, DW core/master setup, and `i2c-ccgx-ucsi.h` for AMD dGPU UCSI child creation.
- Integration role: allocates a `dw_i2c_dev`, configures it from PCI identity, then hands off to `i2c_dw_probe()`.
- Risks: several platforms depend on hardcoded timing presets instead of firmware data; AMD NAVI probe adds a child UCSI client after adapter registration, so failure there must unwind the adapter cleanly; bus numbering is partly derived from PCI device/function layout and is platform-specific.
