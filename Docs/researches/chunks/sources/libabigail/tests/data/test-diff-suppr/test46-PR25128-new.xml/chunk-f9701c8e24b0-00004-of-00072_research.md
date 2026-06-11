## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial XML corpus for a libabigail ABI-diff suppression test. The visible chunk is an exported ELF symbol table fragment, apparently from a large Linux-kernel-like binary/interface snapshot, used as “new” input for PR25128-related ABI comparison.

**Important symbols/configuration:** The chunk consists almost entirely of `<elf-symbol>` elements with attributes:
- `name`: exported symbol name.
- `type='func-type'`: all visible entries are function symbols.
- `binding`: mostly `global-binding`, with some `weak-binding` entries such as `page_is_ram`, `pci_fixup_cardbus`, and `probe_kernel_write`.
- `visibility='default-visibility'`
- `is-defined='yes'`

Visible symbol families include networking (`netdev_*`, `netif_*`, `netlink_*`, `nf_*`), device tree (`of_*`), PCI/PCIe (`pci_*`, `pcie_*`, `pcim_*`), PHY/pinctrl/platform/PM subsystems, proc/sysctl, regmap, radix/rhashtable/rbtree/RCU helpers, ring buffer, RTC, rtnetlink, and SCSI.

**Dependencies:** The XML depends on libabigail’s ABI corpus format and parser understanding `<elf-symbol>` records. The visible data does not define function signatures or type bodies; it only declares symbol table entries and their linkage/visibility metadata.

**Integration role:** This file likely acts as fixture input for `abidiff`/suppression tests. The “new” suffix implies it is paired with an “old” corpus and possibly suppression specifications to verify expected ABI-diff filtering behavior.

**Risks:** Because this is a very large generated fixture, small accidental edits to symbol names, binding, visibility, or definition flags can change test expectations. Truncated or malformed XML around chunk boundaries would break parser-based tests. Weak-vs-global binding is ABI-relevant and should not be normalized casually.

**Study notes:** Treat this as ABI test data, not hand-authored source logic. For investigation, compare symbol presence and attributes against the paired old XML and suppression file, focusing on symbols affected by PR25128 rather than reviewing the full exported-symbol inventory manually.
