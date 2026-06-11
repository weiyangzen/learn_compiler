# Research: sources/bpf-next/include/linux/kho_radix_tree.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kho_radix_tree.h`
- Purpose: public API for a radix tree used to track preserved physical pages across kexec handover.
- Important symbols/config: `struct kho_radix_tree` contains only `root` and a protecting `mutex`; `kho_radix_tree_walk_callback_t` exposes tree iteration as `(phys_addr_t, order)` callbacks. `CONFIG_KEXEC_HANDOVER` gates live implementations vs `-EOPNOTSUPP` stubs.
- Integration role: client code owns the root/mutex lifecycle and uses `kho_radix_add_page()`, `kho_radix_del_page()`, and `kho_radix_walk_tree()` against the ABI-defined node/leaf layouts from `kexec_handover.h`.
- Risks/study notes: this header deliberately separates algorithm API from on-memory ABI structures. Readers should study it together with the KHO radix ABI constants; the tree representation is not self-describing here.
