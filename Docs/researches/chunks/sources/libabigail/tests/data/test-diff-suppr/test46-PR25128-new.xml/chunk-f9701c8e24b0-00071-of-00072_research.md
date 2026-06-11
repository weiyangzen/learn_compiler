## Chunk: `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This is a generated libabigail ABIXML test fixture, apparently the “new” ABI side for a diff/suppression regression test. The visible chunk describes 64-bit AArch64 kernel/module ABI surfaces, mostly Android common-mainline kernel objects, using `<abi-corpus>`, `<abi-instr>`, ELF symbol tables, type declarations, layout offsets, and function signatures.

Important visible ABI areas:

- `net/vmw_vsock/*`: exports VSOCK core APIs and state such as `vsock_table_lock`, `vsock_bind_table`, `vsock_connected_table`, `vm_sockets_get_local_cid`, `__vsock_core_init`, `vsock_core_exit`, socket lookup/removal helpers, tap delivery helpers, and `virtio_transport_*` operations.
- VSOCK structs include `sockaddr_vm`, `vsock_transport`, `vsock_transport_recv_notify_data`, `vsock_transport_send_notify_data`, `vsock_tap`, `virtio_vsock_pkt`, `virtio_vsock_hdr`, and `virtio_vsock_sock`, with explicit bit sizes and member offsets.
- Generic kernel library ABI appears for `delay.c`, `argv_split.c`, `chacha.c`, `cmdline.c`, `cpumask.c`, `ctype.c`, `idr.c`, `klist.c`, `kobject.c`, `kobject_uevent.c`, `radix-tree.c`, `rbtree.c`, `siphash.c`, `string.c`, `vsprintf.c`, `xarray.c`, and others.
- The chunk begins a second ABI corpus for `sdhci-pltfm.ko`, listing global ELF function symbols such as `sdhci_pltfm_init`, `sdhci_pltfm_register`, `sdhci_pltfm_suspend`, and object symbol `sdhci_pltfm_pmops`.
- `sdhci-pltfm.c` exposes large MMC/SDHCI data structures including `sdhci_host` and `sdhci_ops`, with many hardware, DMA, clock, IRQ, tuning, timer, and callback fields.

Dependencies are encoded as ABIXML type references rather than source includes. Many `type-id-*` values point to definitions outside this chunk, so their concrete C spelling is not always visible. The fixture depends on stable libabigail XML schema semantics, ELF symbol identity, DWARF-derived file/line metadata, and exact kernel struct layouts.

Integration role: this file is test data, not executable code. It is meant to be consumed by libabigail test tooling to compare ABI corpora and verify that suppression behavior handles this PR25128 case. The value is in precise generated structure: symbol names, type graph IDs, function signatures, struct sizes, member offsets, visibility, binding, and file provenance.

Risks and study notes:

- Do not hand-edit casually: type IDs, offsets, and cross-references must remain internally consistent XML.
- Changes to any visible struct layout or exported function signature can alter ABI diff behavior.
- Anonymous structs/unions, typedef-backed names, callback function pointer types, and declaration-only structs are important for libabigail comparison accuracy.
- This chunk is partial; conclusions about the full test expectation, paired “old” XML, or suppression rule must come from adjacent unavailable files.
