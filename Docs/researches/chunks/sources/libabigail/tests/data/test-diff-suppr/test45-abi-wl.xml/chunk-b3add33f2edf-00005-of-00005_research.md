## `sources/libabigail/tests/data/test-diff-suppr/test45-abi-wl.xml`

This chunk is the tail of a libabigail ABIXML test fixture. It records ABI type metadata for an `elf-arm-aarch64` corpus group, mostly 64-bit pointer type definitions and function type signatures, then closes the active ABI corpus and lists additional kernel module corpora.

Important visible symbols and structures:
- Many `<pointer-type-def>` entries map `type-id-*` references to 64-bit pointer ABI types.
- One `<qualified-type-def>` marks `type-id-221` as `volatile`, producing `type-id-635`.
- Exported function declaration:
  - `PageMovable`
  - `mangled-name='PageMovable'`
  - source location `mm/compaction.c:96`
  - global/default visibility
  - parameter `page` with `type-id-591`
  - return type `type-id-202`
  - ELF symbol id `PageMovable`
- Many `<function-type>` entries define ABI-level call signatures using only `type-id-*` references.
- The file closes with empty ABI corpora for:
  - `8250_of.ko`
  - `dummy_hcd.ko`
  - `sdhci-pltfm.ko`
  - `sdhci.ko`
  - `mmc_core.ko`
  - `mmc_block.ko`

Dependencies and integration role:
- Depends on libabigail’s ABIXML schema and type-id cross-reference model.
- The visible data is not standalone: most referenced `type-id-*` definitions are outside this chunk.
- It participates as test data under `tests/data/test-diff-suppr`, likely consumed by ABI diff/suppression tests.
- The architecture is explicitly `elf-arm-aarch64`, and all visible pointer/function type sizes use 64-bit ABI assumptions.

Risks:
- Manual edits are high risk because `type-id-*` values are dense cross-references; renumbering or deleting one entry can invalidate later references.
- Ordering may matter for fixture stability and expected test output.
- The chunk begins mid-element, so validating this excerpt alone would fail; it must be interpreted as part of the full XML file.
- Empty `<abi-corpus>` entries are still semantically meaningful fixture content and should not be removed casually.

Study notes:
- Treat this as generated ABI fixture data, not hand-authored application logic.
- `PageMovable` is the only human-readable function declaration visible in this chunk; most other behavior is encoded through anonymous function type signatures.
- For debugging test failures, trace from named declarations like `PageMovable` to their referenced `type-id-*` definitions in earlier parts of the file.
