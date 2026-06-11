## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a mid-file slice of a libabigail ABI fixture, not executable code. It serializes Linux kernel ABI surface as `<abi-instr>` groups keyed by source path, with cross-referenced `type-id`s, `elf-symbol-id`s, layouts, callback signatures, and exported function declarations. The chunk begins in the middle of an element, so it is not independently parseable.

Visible coverage is heavily USB- and input-subsystem oriented. The XML records exported USB core/gadget symbols such as `usb_phy_roothub_*`, `usb_hcd_pci_*`, `usb_descriptor_fillbuf`, `usb_add_function`, `usb_composite_probe`, `usb_gadget_*`, `usb_ep_*`, FunctionFS symbols like `ffs_name_dev`/`ffs_single_dev`, and accessory/configfs helpers. It also captures large ABI-relevant struct layouts from headers such as `include/linux/usb/gadget.h`, `include/linux/usb/composite.h`, and `drivers/usb/gadget/function/u_fs.h`, including callback-heavy objects like `usb_function`, `usb_configuration`, `usb_composite_dev`, `usb_gadget`, `usb_ep_ops`, `usb_gadget_driver`, `ffs_data`, and `ffs_function`. Later entries pivot to input/serio/RTC: `serio_*`, `ps2_*`, `input_*`, `input_mt_*`, `input_ff_*`, and `rtc_*`, plus their associated struct layouts from `include/linux/input.h`, `include/linux/serio.h`, and UAPI headers.

Important schema mechanics in this slice:
- `<abi-instr path='...'>` partitions declarations by original source file.
- `<class-decl>`, `<enum-decl>`, `<union-decl>`, and `<array-type-def>` encode ABI-visible type shape, including exact bit offsets.
- `<function-type>` nodes define callback signatures later referenced by struct members through pointer `type-id`s.
- Exported variables such as `usb_hcd_pci_pm_ops`, `ffs_lock`, `serio_bus`, and `input_class` are preserved as `<var-decl>`.
- Header-origin metadata matters: many runtime source files depend on ABI described from `include/linux/...` and `include/uapi/linux/...`, which is exactly what libabigail needs for cross-file ABI comparison.

Integration role: this fixture likely feeds suppression/diff tests by providing a realistic, dense ABI corpus with many subsystems, nested callbacks, bitfields, arrays, and exported symbols. The USB gadget and input portions are especially useful because they combine deep type graphs with broad symbol tables, stressing name/type resolution and suppression matching.

Risks and caveats:
- Chunk-only view means many `type-id` definitions and surrounding XML context are missing; do not treat this slice as self-contained.
- Layout offsets that look odd are ABI encodings, not necessarily source bugs.
- If this fixture is regenerated from a newer kernel/libabigail version, tests may fail due to symbol/type churn rather than product regressions.
- Because test behavior may depend on exact symbol names and header paths, even “harmless” fixture edits can invalidate suppression expectations.

Study notes:
- Read this file as an ABI graph, not as ordinary XML data.
- Trace from exported functions to parameter `type-id`s, then to header-defined structs/enums.
- The callback tables in `usb_function`, `usb_gadget_ops`, `usb_ep_ops`, `serio_driver`, and `input_handler` are the highest-signal ABI hotspots in this chunk.
- For research, grouping by subsystem (`drivers/usb/*`, `drivers/input/*`, `drivers/rtc/*`) is more useful than reading by raw `type-id` order.
