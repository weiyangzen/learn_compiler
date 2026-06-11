# Research: sources/bpf-next/drivers/net/ethernet/intel/Kconfig

Source group: `group-002475-e9214b8c0c86`
Grouped report: `Docs/researches/groups/group-002475-e9214b8c0c86_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/Kconfig`
Purpose: Kconfig menu for Intel Ethernet drivers. It exposes per-driver build options, dependency rules, and optional feature toggles for Intel NIC families.

Important symbols/configuration:
- Vendor gate: `NET_VENDOR_INTEL` wraps all Intel driver options.
- Shared submenus: `source "drivers/net/ethernet/intel/libeth/Kconfig"` and `libie/Kconfig`.
- Main drivers: `E100`, `E1000`, `E1000E`, `IGB`, `IGBVF`, `IXGBE`, `IXGBEVF`, `I40E`, `I40EVF`, `ICE`, `FM10K`, `IGC`, plus `source .../idpf/Kconfig`.
- Feature toggles layered on primary drivers: `E1000E_HWTS`, `IGB_HWMON`, `IGB_DCA`, `IXGBE_HWMON`, `IXGBE_DCA`, `IXGBE_DCB`, `IXGBE_IPSEC`, `IXGBEVF_IPSEC`, `I40E_DCB`, `ICE_HWMON`, `ICE_SWITCHDEV`, `ICE_HWTS`, `IGC_LEDS`.
- Migration alias: `IAVF` is a silent symbol selected by `I40EVF` to preserve old config behavior while building `iavf`.

Dependencies/integration:
- Expresses kernel-feature coupling such as `PCI`, `PCI_MSI`, `PTP_1588_CLOCK_OPTIONAL`, `DEBUG_FS`, `NET_DEVLINK`, `PLDMFW`, `GNSS`, `DPLL`, `XFRM_OFFLOAD`, `LEDS_CLASS`.
- Several drivers `select` shared internal libraries (`LIBIE`, `LIBIE_ADMINQ`, `LIBETH_XDP`) and subsystem support.

Risks:
- Silent `select` chains can expand build surface unexpectedly.
- `IAVF`/`I40EVF` aliasing is easy to misread: `CONFIG_IAVF` mirrors `CONFIG_I40EVF`, but the user-facing prompt remains on `I40EVF`.
- Optional feature booleans often depend on built-in/module compatibility constraints like `!(DRIVER=y && FEATURE=m)`.

Study notes:
- For build reasoning, start from the target driver symbol, then trace `depends on` and `select`.
- This file is useful for mapping which Intel families share common internal libraries versus standalone code.
