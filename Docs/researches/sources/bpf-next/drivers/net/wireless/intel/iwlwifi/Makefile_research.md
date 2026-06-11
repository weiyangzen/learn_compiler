# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/Makefile

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/Makefile`
- Purpose: defines build composition of the modern `iwlwifi` module and its subdirectories.
- Important symbols/configuration: `iwlwifi-objs` assembles common core, PCIe transport, firmware helpers, NVM/PHY/debug pieces; conditional object inclusion uses `CONFIG_IWLDVM`, `CONFIG_IWLMVM`, `CONFIG_IWLMLD`, `CONFIG_ACPI`, `CONFIG_EFI`, `CONFIG_IWLWIFI_DEBUGFS`, `CONFIG_IWLWIFI_DEVICE_TRACING`; subdirs `dvm/`, `mvm/`, `mei/`, `mld/`, `tests/` are built separately.
- Dependencies/integration: reflects the layering seen in Kconfig: one shared base module plus per-opmode modules and per-generation config tables under `cfg/`.
- Risks/study notes: the `cfg/*.o` files are compiled conditionally by opmode, so “device support exists” depends on both file presence and Kconfig selection. `CFLAGS_pcie/drv.o += -Wno-override-init` hints that some config tables intentionally rely on designated initializer override patterns.
