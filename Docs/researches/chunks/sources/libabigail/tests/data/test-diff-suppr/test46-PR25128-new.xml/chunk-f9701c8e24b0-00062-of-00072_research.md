## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial libabigail ABI XML test fixture, representing the “new” ABI side for `test46-PR25128`. This chunk records exported ELF-visible declarations from an Android common-mainline kernel build, mostly `net/netfilter` and `net/ipv4` translation units.

**Important symbols/configuration:** The XML is structured as repeated `<abi-instr>` blocks with `version='1.0'`, `address-size='64'`, and `language='LANG_C89'`. It captures ABI types through `class-decl`, `union-decl`, `enum-decl`, `typedef-decl`, pointer/qualified type nodes, and exported `function-decl`/`var-decl` entries with `elf-symbol-id`.

Visible ABI areas include:
- Conntrack helper/extension/event APIs: `nf_conntrack_helper_register`, `nf_ct_ext_add`, `nf_conntrack_eventmask_report`, `nf_ct_seq_adjust`.
- NAT APIs/hooks: `nf_nat_setup_info`, `nf_nat_packet`, `nf_nat_redirect_ipv4`, `nf_nat_masquerade_ipv6`, `nf_nat_*_hook`.
- Protocol helpers: FTP, Amanda, H323, IRC, PPTP, TFTP, GRE.
- `x_tables.c` registration, lookup, compat, table, counter, and hook allocation APIs.
- IPv4 routing/output/options/fragmentation/protocol peer APIs such as `ip_route_output_flow`, `ip_defrag`, `ip_options_compile`, `ip_local_out`, `inet_add_protocol`.

**Dependencies:** This fixture depends on stable internal `type-id-*` references across the full XML file. Many visible declarations point to type IDs defined outside this chunk, so this excerpt is not independently complete. It also embeds source-origin metadata from kernel headers and C files under `/ws/android/kernel/aosp/common-mainline/common/...`.

**Integration role:** In libabigail tests, this file is consumed as ABI input rather than compiled source. It likely participates in diff/suppression validation by giving `abidiff` or related test tooling a large real-world ABI graph with kernel exported symbols, layout offsets, bitfields, function pointer hooks, and UAPI structs.

**Risks:** Because this is generated ABI data, manual edits are high risk: changing a `type-id`, layout offset, symbol name, or declaration order can alter test behavior. Anonymous unions/structs, bitfield offsets, flexible/infinite arrays, and cross-chunk type references are especially fragile. The chunk only shows declarations, not function bodies, so behavioral conclusions about kernel implementation should not be drawn from it.

**Study notes:** Read this as a serialized ABI graph. Track `elf-symbol-id` for exported symbol coverage, `filepath`/`line` for source provenance, and `layout-offset-in-bits`/`size-in-bits` for ABI layout sensitivity. For debugging test failures, compare symbol presence and type layout changes rather than source logic.
