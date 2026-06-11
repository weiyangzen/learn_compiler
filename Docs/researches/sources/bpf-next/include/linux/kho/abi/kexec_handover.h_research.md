# Research: sources/bpf-next/include/linux/kho/abi/kexec_handover.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kho/abi/kexec_handover.h`
- Purpose: stable ABI definition for Kexec Handover (KHO), describing how preserved state is passed across kernels using an FDT plus serialized memory structures.
- Important symbols/config: FDT root compatibility is `KHO_FDT_COMPATIBLE` (`"kho-v3"`). Properties include `preserved-memory-map`, `preserved-data`, and `blob-size`. Serializable pointer helpers are `DECLARE_KHOSER_PTR`, `KHOSER_STORE_PTR`, and `KHOSER_LOAD_PTR`.
- Data layout/integration: defines the vmalloc-preservation ABI via `struct kho_vmalloc_hdr`, `struct kho_vmalloc_chunk` (one page, with static assert), and `struct kho_vmalloc`. It also defines the persistent-memory tracker ABI via `enum kho_radix_consts`, `struct kho_radix_node`, and `struct kho_radix_leaf`.
- Risks/study notes: this file is explicitly ABI-contract-heavy; comments say any layout/property change is breaking and requires compatibility version bumps. It depends on page geometry (`PAGE_SIZE`, `PAGE_SHIFT`), bit math, and `virt_to_phys`/`phys_to_virt`. The radix constants are computed at compile time and are tightly coupled to page size and word size.
