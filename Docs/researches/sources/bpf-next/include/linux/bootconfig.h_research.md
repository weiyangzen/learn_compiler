# Research: sources/bpf-next/include/linux/bootconfig.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bootconfig.h`
- Purpose: defines the in-kernel XBC (extra boot config) tree format, parser entry points, and traversal helpers; also partially shared with `tools/bootconfig`.
- Important symbols:
  - Magic/alignment constants: `BOOTCONFIG_MAGIC`, `BOOTCONFIG_ALIGN`.
  - `xbc_calc_checksum()` is a simple byte-sum checksum for embedded bootconfig payloads.
  - `struct xbc_node` is a packed tree node with 16-bit indexes for sibling/child/parent/data.
  - Node classifiers: `xbc_node_is_value()`, `xbc_node_is_key()`, `xbc_node_is_array()`, `xbc_node_is_leaf()`.
  - Tree APIs: root/parent/child/next/data getters, search helpers, iteration macros, key composition, parser init/cleanup, and embedded config accessor.
- Configuration/state:
  - Hard limits are compile-time constants: `XBC_DATA_MAX`, `XBC_NODE_MAX`, `XBC_KEYLEN_MAX`, `XBC_DEPTH_MAX`.
  - `CONFIG_BOOT_CONFIG_EMBED` gates `xbc_get_embedded_bootconfig()`.
  - `__KERNEL__` changes included headers and intended consumers.
- Dependencies: kernel init section annotations, kernel types, and externally implemented parser/tree storage.
- Integration role: central ABI for early boot config parsing and later lookup/traversal by kernel subsystems; macros support structured iteration without exposing parser internals.
- Risks:
  - Packed `u16` indexing caps scale and makes corruption-sensitive parsing.
  - Many helpers assume a well-formed tree; iteration macros will misbehave if parent/child links are invalid.
  - `__init`-annotated functions/data imply boot-time lifetime assumptions.
- Study notes: the header is mostly interface and traversal semantics; actual parsing, storage backing, and error handling live elsewhere.
