## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial XML ABI corpus fixture for libabigail tests. The visible chunk describes an `abi-corpus-group` for `elf-arm-aarch64` containing one ABI corpus at path `vmlinux`, with a very large `<elf-function-symbols>` inventory.

**Important configuration/symbols:** The root visible configuration is `architecture='elf-arm-aarch64'`. Every visible entry is an `<elf-symbol>` with attributes such as `name`, `type='func-type'`, `binding`, `visibility='default-visibility'`, and `is-defined='yes'`. Most symbols use `global-binding`; a few use `weak-binding`, including compiler/runtime-style helpers such as `__clzdi2`, `__clzsi2`, `__ctzdi2`, `__ctzsi2`, `abort`, and some I/O copy helpers.

**Symbol coverage:** The visible symbol set looks like a Linux kernel `vmlinux` export-style ABI surface. It includes compression APIs (`LZ4_*`, `ZSTD_*`), memory/page helpers, block layer APIs (`blk_*`, `bio_*`, `bdev*`), networking (`cfg80211_*`, `bpf_*`, `arp_*`, `bt_*`), crypto (`crypto_*`, `aes_*`, `chacha_*`, `crc*`), clocks and CPU power/frequency management (`clk_*`, `cpufreq_*`, `cpuidle_*`), device/bus/class helpers, and filesystem/VFS symbols.

**Dependencies:** This is data, not executable source. Its effective dependencies are the libabigail XML ABI corpus parser and any test harness that loads this file as the “new” ABI input. The format depends on libabigail’s expected element and attribute names for ELF symbol metadata.

**Integration role:** Given the path `tests/data/test-diff-suppr/test46-PR25128-new.xml`, this file is part of a diff-suppression regression fixture pair or set. The visible content provides the “new” side’s function-symbol table for comparing ABI changes against another corpus and suppression rules.

**Risks:** The file is extremely sensitive to XML well-formedness and exact symbol spelling. Truncation, malformed attributes, duplicate or missing symbols, or wrong `binding`/`is-defined` values could change ABI diff results. Because this chunk ends mid-element at `debugfs_attr_read`, the complete file must be checked before drawing conclusions about closing tags or later declarations.

**Study notes:** Treat this as ABI test input rather than kernel implementation. The main thing to study is how libabigail represents exported ELF function symbols and how symbol metadata feeds diff suppression behavior. For this chunk, no function signatures, types, source locations, variable symbols, or suppression rules are visible.
