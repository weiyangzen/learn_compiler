## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

**Purpose:** Partial `libabigail` ABI XML fixture for `test-diff-suppr`. The chunk records 64-bit C89 ABI metadata: translation-unit paths, exported function/variable declarations, type IDs, struct/union/enum layouts, pointer/qualified/function types, sizes, and member bit offsets.

**Important visible ABI areas:**
- PCI/MSI tail: exported `drivers/pci/msi.c` symbols such as `pci_enable_msi`, `pci_enable_msix_range`, `pci_alloc_irq_vectors_affinity`, `pci_free_irq_vectors`, `pci_irq_vector`, `pci_msi_create_irq_domain`.
- DesignWare PCIe: `dw_pcie`, `pcie_port`, `dw_pcie_ep`, host/EP/core ops structs; functions like `dw_pcie_find_capability`, `dw_pcie_read/write`, `dw_pcie_read_dbi`, `dw_pcie_wait_for_link`, plus host init/deinit/setup symbols.
- HDMI helpers: full visible ABI for HDMI infoframe structs/enums/unions and exported init/check/pack/log/unpack functions.
- Backlight/fbdev: `backlight_device`, `backlight_properties`, `backlight_ops`, large `fb_info` and UAPI framebuffer structs; exported backlight registration, notifier, OF lookup, and devm helpers.
- AMBA bus: `amba_driver`, `amba_device`, `amba_id`, exported bus/device registration and resource helpers, and global `amba_bustype`.
- Clock subsystem: `clk_bulk_data`, `clk_lookup`, `clk_hw`, `clk_init_data`, `clk_ops`, `clk_rate_request`, plus exported `clk_get/put`, bulk get/prepare/enable APIs, clkdev registration helpers, and many core `clk.c` APIs up to a truncated `of_clk_add_hw_provider` area.

**Dependencies and integration role:** ABI relationships are expressed through opaque `type-id-*` references shared across adjacent `abi-instr` blocks. Many declarations depend on Linux kernel headers named in `filepath` attributes, especially `include/linux/*`, `include/uapi/linux/fb.h`, `drivers/pci/controller/dwc/pcie-designware.h`, and `include/linux/clk-provider.h`. As a test fixture, this file likely feeds libabigail diff/suppression tests rather than being compiled directly.

**Risks:** This is generated, layout-sensitive data. Hand edits can easily break cross-referenced `type-id` links, struct sizes, bit offsets, function signatures, or XML well-formedness. The chunk starts and ends mid-document, so no conclusions should be drawn about total file validity or complete symbol coverage from this view alone.

**Study notes:** Treat `abi-instr path=...` as the source compilation unit boundary. For ABI behavior, the exported `function-decl`, `var-decl`, and concrete `class-decl` layouts are the highest-value records; pointer and function-type declarations mainly provide signature plumbing. The visible data is useful for studying how libabigail models Linux kernel ABI surfaces across drivers, core subsystems, and UAPI-backed structs.
