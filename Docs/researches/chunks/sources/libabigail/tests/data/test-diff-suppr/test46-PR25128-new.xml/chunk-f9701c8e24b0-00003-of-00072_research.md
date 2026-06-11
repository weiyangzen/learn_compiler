## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** This chunk is ABI XML test data containing a large flat `<elf-symbol>` inventory. It records defined exported function symbols, apparently from a kernel-like binary surface, for use by libabigail diff/suppression tests.

**Important symbols/configuration:** Each visible entry has `type='func-type'`, `visibility='default-visibility'`, and `is-defined='yes'`. Most use `binding='global-binding'`; notable weak bindings include `memcmp`, `memmove`, `memset`, and `memory_block_size_bytes`. Symbol names span many subsystems: generic VFS/block helpers, GPIO/GPIOD, HID/HCI, I2C/MDIO, IEEE80211, IPv4/IPv6/INET, IRQ domains, JBD2, kobject/kthread/timekeeping, media/MIPI, memory allocation, mutexes, and networking/NAPI.

**Dependencies:** The data depends on libabigail’s XML corpus format and symbol model. This chunk only shows symbol declarations, not the enclosing corpus metadata, type graph, paired “old” XML, suppression file, or expected diff output.

**Integration role:** As the “new” side of `test46-PR25128`, this file likely feeds an ABI comparison where symbol presence/binding/visibility participates in regression coverage for diff suppression behavior. The huge symbol table gives the test broad exported-ABI coverage.

**Risks:** The file is not meaningful as standalone XML from this chunk because it begins and ends mid-document. Hand edits are brittle: changing symbol spelling, binding, visibility, or ordering could alter ABI comparison results or fixture matching. The list is large enough that accidental duplicate/removal noise may be hard to review manually.

**Study notes:** Treat this as generated or captured ABI fixture data. Use an XML-aware parser or libabigail tooling for inspection rather than line-oriented edits. When studying the test, compare this “new” file against the corresponding “old” fixture and suppression rules to identify which symbol/type changes PR25128 is exercising.
