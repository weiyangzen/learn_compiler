## `sources/bpf-next/include/linux/pci.h`
Core kernel PCI API header. It defines the main object model (`struct pci_dev`, `struct pci_bus`, `struct pci_host_bridge`, `struct pci_driver`, `struct pci_ops`, `struct pci_error_handlers`), resource numbering, capability helpers, driver-registration macros, config-space accessors, MSI/MSI-X APIs, power-management/reset APIs, hotplug hooks, SR-IOV hooks, fixup declaration macros, and many `CONFIG_*`-gated stubs.

- Important symbols/configuration:
  - Resource layout constants: `PCI_STD_RESOURCES`..`PCI_NUM_RESOURCES`, bridge window macros, `DEVICE_COUNT_RESOURCE`.
  - State/typing enums: `pci_power_t`, `pci_channel_state_t`, `pcie_reset_state_t`, `pci_dev_flags_t`, `pci_bus_flags_t`, `pci_bus_speed`, `pcie_link_width`, `pci_ers_result_t`.
  - Major data structures:
    - `struct pci_dev`: per-function state, capability offsets, power/link flags, resources, MSI state, optional feature blocks under `CONFIG_PCIE*`, `CONFIG_PCI_*`.
    - `struct pci_bus`: hierarchy, routed resources, bus numbering, ops, bridge/device embedding.
    - `struct pci_host_bridge`: root-bus controller object plus policy flags and arch callbacks.
    - `struct pci_driver`: match table plus lifecycle callbacks.
  - Registration and matching macros: `PCI_DEVICE`, `PCI_DEVICE_SUB`, `PCI_DEVICE_CLASS`, `PCI_VDEVICE`, `pci_register_driver`, `module_pci_driver`, `builtin_pci_driver`.
  - Fixup ABI: `struct pci_fixup`, `enum pci_fixup_pass`, `DECLARE_PCI_FIXUP_*`; these place descriptors in linker sections and are ABI/tooling-relevant.
  - Heavy compile-time feature partitioning via `CONFIG_PCI`, `CONFIG_PCI_MSI`, `CONFIG_PCI_IOV`, `CONFIG_PCIEASPM`, `CONFIG_PCIE_PTM`, `CONFIG_ACPI`, `CONFIG_OF`, etc., with real APIs when enabled and inline fallbacks otherwise.

- Dependencies:
  - Pulls in broad kernel infrastructure: device model, resources, IRQ/MSI, DMA, kobject/sysfs, I/O mapping, ACPI/OF-facing types, and UAPI PCI constants from `uapi/linux/pci.h`.
  - Depends on `include/linux/pci_ids.h` for shared vendor/device/class identifiers.
  - Includes `asm/pci.h` at the end for arch-specific overrides/extensions.

- Integration role:
  - This is the central contract between PCI core, architecture code, bus enumeration, hotplug, power management, error recovery, and individual PCI drivers.
  - Consumers use it both as a type definition boundary and as a feature-dispatch surface controlled by Kconfig.

- Risks:
  - `struct pci_dev`/`struct pci_bus` layout is large and Kconfig-sensitive; out-of-tree code that assumes field presence/order is fragile.
  - Many helpers silently degrade to stubs under disabled `CONFIG_*`; callers must understand whether “success”, `-ENOSYS`, or `false` is the fallback.
  - Fixup macros are linker-section based and have special handling for `CONFIG_HAVE_ARCH_PREL32_RELOCATIONS` and `CONFIG_LTO_CLANG`; toolchain/relocation changes can break discovery.
  - Concurrency matters: some helpers explicitly lock (`pcie_capability_clear_and_set_word()` special-cases registers); others expose raw state that is only safe with PCI core locking conventions.

- Study notes:
  - Read this header as the PCI subsystem index: object model first, then accessors/lifecycle, then optional subsystems.
  - The inline helpers reveal intended invariants, e.g. root-bus detection uses `parent`, not `self == NULL`; VF/PF normalization goes through `pci_physfn()`.
  - The `#ifdef CONFIG_PCI` split is important for understanding what generic drivers may assume at compile time.

## `sources/bpf-next/include/linux/pci_hotplug.h`
Thin hotplug-core interface for PCI slot management. It defines the callback table hotplug drivers implement and the registration lifecycle for exposing a physical slot to the generic hotplug core.

- Important symbols/configuration:
  - `struct hotplug_slot_ops`: operational callbacks such as `enable_slot`, `disable_slot`, LED/status queries, and optional `reset_slot`.
  - `struct hotplug_slot`: public-facing slot wrapper tying ops to the core-managed `struct pci_slot`, module owner, and module name.
  - Registration APIs: `__pci_hp_register()`, `__pci_hp_initialize()`, `pci_hp_add()`, `pci_hp_del()`, `pci_hp_destroy()`, `pci_hp_deregister()`.
  - Convenience macros `pci_hp_register()` and `pci_hp_initialize()` inject `THIS_MODULE` and `KBUILD_MODNAME`.
  - ACPI-gated helpers under `CONFIG_ACPI`: `pciehp_is_native()`, `shpchp_is_native()`, `acpi_get_hp_hw_control_from_firmware()`, ejectability checks. Non-ACPI stubs default to permissive/native behavior.

- Dependencies:
  - Relies on `struct pci_slot`/`pci_slot_name()` from `linux/pci.h`.
  - Uses module infrastructure and optionally ACPI types/APIs.

- Integration role:
  - Sits between controller-specific hotplug drivers (PCIe hotplug, SHPC, ACPI-mediated implementations) and the common PCI hotplug core/userspace-visible slot model.
  - `hotplug_is_native()` centralizes the policy check for whether OS-native hotplug handling applies for a bridge.

- Risks:
  - The non-ACPI stub behavior returns “native” for `pciehp_is_native()`/`shpchp_is_native()`, so code paths may differ significantly by Kconfig even with identical source.
  - `reset_slot` is optional and exists partly to avoid secondary-bus-reset side effects; callers must not assume bus reset is always safe.

- Study notes:
  - This header is intentionally narrow: behavior lives in the hotplug core and controller drivers, while this file defines the handshake surface.
  - The distinction between initialization, add, delete, destroy, and deregister suggests separate object setup vs publication/teardown phases.

## `sources/bpf-next/include/linux/pci_ids.h`
Shared constant table for PCI class codes plus vendor/device/subsystem IDs. It is a pure preprocessor registry, not executable logic.

- Important symbols/configuration:
  - Class code constants such as `PCI_BASE_CLASS_DISPLAY`, `PCI_CLASS_STORAGE_SATA_AHCI`, `PCI_CLASS_SYSTEM_PCI_HOTPLUG`, `PCI_CLASS_MEMORY_CXL`.
  - Vendor/device/subvendor/subdevice IDs, e.g. `PCI_VENDOR_ID_INTEL`, `PCI_VENDOR_ID_ALIBABA`, `PCI_VENDOR_ID_CXL`, many `PCI_DEVICE_ID_*` entries.
  - File comment sets maintenance policy: only add entries shared between multiple drivers, and keep numeric sort order.

- Dependencies:
  - No functional dependencies beyond standard preprocessing; consumed by many drivers and helpers such as PCI ID tables and capability/vendor matching.

- Integration role:
  - Normalizes shared numeric identifiers across the tree so drivers can build portable `pci_device_id` tables and vendor-specific feature checks without duplicating literals.
  - Also feeds non-driver helpers, e.g. `pcie-dwc.h` uses vendor IDs from here.

- Risks:
  - This is only a shared subset, not exhaustive hardware coverage; absence of an ID here does not mean kernel support is absent.
  - Duplicate aliases are explicit in places (`PCI_VENDOR_ID_FREESCALE` / `PCI_VENDOR_ID_NXP`, `PCI_VENDOR_ID_CREATIVE` / `PCI_VENDOR_ID_ECTIVA`); consumers must understand semantic aliasing.
  - As a macro-only ABI surface, name collisions or redefinitions would be compile-time disruptive.

- Study notes:
  - For repository study, focus on IDs actually referenced elsewhere; most of the file is catalog data.
  - The class constants are often more structurally important than individual vendor IDs because they drive generic matching logic.

## `sources/bpf-next/include/linux/pcie-dwc.h`
Small helper header for DesignWare PCIe VSEC identification, specifically RASDES-related VSEC tuples keyed by vendor.

- Important symbols/configuration:
  - `struct dwc_pcie_vsec_id` with `vendor_id`, `vsec_id`, `vsec_rev`.
  - `dwc_pcie_rasdes_vsec_ids[]`: static const table listing supported vendor/VSEC-revision combinations for Alibaba, Ampere, Qualcomm, Rockchip, and Samsung, terminated by an all-zero sentinel.
  - Comment explicitly notes VSEC IDs are vendor-defined per PCIe spec, so identical numeric VSEC IDs are not globally meaningful.

- Dependencies:
  - Includes `linux/pci_ids.h` for vendor constants.

- Integration role:
  - Provides a canonical lookup table for DWC-based code that needs to recognize a vendor-specific RASDES VSEC encoding without hardcoding raw IDs in multiple places.

- Risks:
  - Matching requires all three fields; vendor-specific reuse of `vsec_id = 0x02` makes overly generic matching unsafe.
  - Static table scope means supported vendors are compile-time fixed here; missing entries would cause feature non-detection rather than fallback interpretation.

- Study notes:
  - This file is data-driven rather than algorithmic; useful to trace where `dwc_pcie_rasdes_vsec_ids` is consumed.
  - The 2025 copyright update suggests active maintenance around newer DWC PCIe integrations.

## `sources/bpf-next/include/linux/pcs-lynx.h`
Public constructor/destructor header for the Lynx PCS implementation used with phylink.

- Important symbols/configuration:
  - Factory APIs: `lynx_pcs_create_mdiodev(struct mii_bus *bus, int addr)` and `lynx_pcs_create_fwnode(struct fwnode_handle *node)`.
  - Teardown API: `lynx_pcs_destroy(struct phylink_pcs *pcs)`.

- Dependencies:
  - Includes `linux/mdio.h` and `linux/phylink.h`; consumers operate at the phylink PCS abstraction layer and can instantiate from either MDIO addressing or firmware-node discovery.

- Integration role:
  - Acts as the external attachment point for MAC/SoC drivers that need a Lynx PCS backend but should only depend on the generic `phylink_pcs` interface.

- Risks:
  - Header exposes no error semantics or ownership rules beyond create/destroy naming; callers need implementation knowledge for lifetime and failure handling.
  - Two construction paths imply potentially different discovery/configuration sources; misuse of the wrong path could miss platform-specific metadata.

- Study notes:
  - This is a narrow façade; the interesting behavior is in the implementation and in phylink callbacks, not here.
  - The API shape mirrors other PCS helpers in this manifest, which suggests a common pattern across Ethernet PCS providers.

## `sources/bpf-next/include/linux/pcs-rzn1-miic.h`
Minimal public API for the Renesas RZ/N1 MIIC PCS provider.

- Important symbols/configuration:
  - `miic_create(struct device *dev, struct device_node *np)` returns `struct phylink_pcs *`.
  - `miic_destroy(struct phylink_pcs *pcs)` tears it down.
  - Only forward declarations are used; no local includes, so this header intentionally keeps coupling low.

- Dependencies:
  - Depends on surrounding compilation unit to provide `struct device`, `struct phylink_pcs`, and device-tree types via other includes.
  - DT-centric construction is visible through the `device_node *np` argument.

- Integration role:
  - Gives MAC/platform drivers a stable entry point for binding to the RZ/N1 MIIC PCS implementation through phylink.

- Risks:
  - Sparse declarations mean compile users must include the right prerequisite headers themselves; include-order mistakes are possible.
  - DT node is mandatory in the signature; there is no alternate MDIO/fwnode constructor visible here.

- Study notes:
  - Compared with `pcs-lynx.h` and `pcs-xpcs.h`, this is the most specialized PCS header in the set.
  - The API suggests a single implementation path tied to platform/DT description rather than a reusable bus abstraction.

## `sources/bpf-next/include/linux/pcs/pcs-mtk-lynxi.h`
MediaTek-specific Lynxi PCS creation API layered on phylink and regmap.

- Important symbols/configuration:
  - `mtk_pcs_lynxi_create(struct device *dev, struct fwnode_handle *fwnode, struct regmap *regmap, u32 ana_rgc3)`.
  - `mtk_pcs_lynxi_destroy(struct phylink_pcs *pcs)`.
  - `ana_rgc3` is an exposed configuration input; from this header alone it appears to be an SoC/register-programming parameter needed at construction time.

- Dependencies:
  - Includes `linux/phylink.h` and `linux/regmap.h`.
  - Uses firmware-node discovery plus direct register map access, indicating tighter SoC integration than the generic Lynx PCS API.

- Integration role:
  - Bridges phylink-facing MAC drivers to a MediaTek-specific PCS implementation that likely programs an embedded analog/digital block via regmap.

- Risks:
  - Constructor takes raw SoC-specific state (`ana_rgc3`), so callers must already know hardware programming context; this is less abstract than other PCS headers.
  - Because it returns `phylink_pcs *`, feature differences are hidden behind the generic interface; unsupported phylink operations would only be discoverable in the implementation.

- Study notes:
  - This looks like a vendor adaptation layer rather than a generic subsystem header.
  - The location under `include/linux/pcs/` distinguishes it from older flat headers and groups it with PCS-specialized helpers.

## `sources/bpf-next/include/linux/pcs/pcs-xpcs.h`
Main public helper API for Synopsys DesignWare XPCS blocks and compatible derivatives. It exposes IDs, AN mode constants, object conversion helpers, and constructors for both full `dw_xpcs` objects and `phylink_pcs` views.

- Important symbols/configuration:
  - AN mode macros: `DW_AN_C73`, `DW_AN_C37_SGMII`, `DW_2500BASEX`, `DW_AN_C37_1000BASEX`, `DW_10GBASER`.
  - Identification enums:
    - `enum dw_xpcs_pcs_id` for PCS identifiers, including native, NXP-specific, and generic Synopsys IDs.
    - `enum dw_xpcs_pma_id` for PMA variants, including native generations and vendor-specific IDs such as `WX_TXGBE_XPCS_PMA_10G_ID` and `MP_FBNIC_XPCS_PMA_100G_ID`.
  - `struct dw_xpcs_info` pairs PCS/PMA IDs.
  - Core APIs:
    - `xpcs_to_phylink_pcs()`
    - `xpcs_get_an_mode()`
    - `xpcs_config_eee_mult_fact()`
    - creators: `xpcs_create_mdiodev()`, `xpcs_create_fwnode()`, `xpcs_create_pcs_mdiodev()`
    - destroyers: `xpcs_destroy()`, `xpcs_destroy_pcs()`

- Dependencies:
  - Includes clocks, fwnode, MDIO, PHY, phylink, and base types, showing this helper spans firmware discovery, register-bus attachment, and phylink integration.

- Integration role:
  - Provides a reusable abstraction for Ethernet MAC drivers using Synopsys XPCS IP or compatible blocks, while still preserving access to the richer internal `dw_xpcs` object when needed.
  - Supports multiple discovery models and multiple silicon IDs, so it functions as both a hardware-ID normalization layer and a phylink PCS provider.

- Risks:
  - Mixed return types (`struct dw_xpcs *` vs `struct phylink_pcs *`) imply two ownership/usage layers; callers must choose the right constructor/destructor pair.
  - ID enums include both canonical “native” values and vendor-specific IDs; matching logic elsewhere must distinguish compatibility vs exact identity.
  - `xpcs_get_an_mode()` depends on `phy_interface_t`; unsupported interfaces likely fail outside this header, so callers need interface discipline.

- Study notes:
  - This is the richest PCS header in the set and likely the best entry point for understanding the project’s phylink/PCS abstraction pattern.
  - The explicit PMA/PCS ID tables suggest the implementation does runtime capability branching rather than relying on one fixed XPCS programming model.
