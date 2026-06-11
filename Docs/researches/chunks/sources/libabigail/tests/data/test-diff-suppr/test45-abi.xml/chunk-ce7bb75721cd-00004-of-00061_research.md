## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial `abixml` ABI fixture from libabigail’s `test-diff-suppr` test data. The visible content is almost entirely an ELF function-symbol inventory, not implementation code: each `<elf-symbol>` records an exported symbol name and ABI-facing properties.

Important configuration visible on nearly every symbol:

- `type='func-type'`: symbol is modeled as a function.
- `binding='global-binding'` for most entries, with some `weak-binding` examples such as `page_is_ram`, `pci_fixup_cardbus`, and `probe_kernel_write`.
- `visibility='default-visibility'`.
- `is-defined='yes'`.

The symbol names are Linux-kernel-like exports spanning many subsystems: memory/page cache, netdev/NAPI/netlink/netfilter, Open Firmware/device tree APIs, PCI/PCIe, PHY, pinctrl, power management, procfs, RCU, radix/rhashtable, regulators, ring buffers, RTC, and rtnetlink. The chunk starts and ends mid-file, including a truncated first/last line, so XML structure outside this excerpt is unavailable.

Dependencies are implicit: this data depends on libabigail’s ABI XML reader and whatever test harness loads `test45-abi.xml` for ABI-diff suppression behavior. It also depends on stable interpretation of ELF symbol attributes, especially global versus weak binding.

Its integration role is as a large binary-interface fixture: it gives libabigail a broad exported-symbol surface to compare, filter, or suppress during tests. The visible chunk supplies symbol-table facts only; no type definitions, function signatures, source locations, or bodies are shown here.

Risks and study notes:

- Manual edits are high risk because a malformed tag or reordered/truncated symbol can invalidate a large XML fixture.
- Weak bindings are ABI-significant and should not be normalized away when studying diff behavior.
- The visible data cannot explain semantic compatibility of functions; it only establishes exported symbol presence and symbol metadata.
- When investigating a suppression result, correlate symbol names here with surrounding type/signature entries elsewhere in the XML before drawing conclusions.
