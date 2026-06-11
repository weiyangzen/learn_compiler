# Research: sources/bpf-next/rust/kernel/mm/virt.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/mm/virt.rs`
- Purpose: VMA access/configuration layer with read-only `VmaRef`, `VM_MIXEDMAP`-qualified `VmaMixedMap`, and initialization-time `VmaNew`.
- Important symbols: `VmaRef` exposes `mm`, `flags`, `start`, `end`, `zap_vma_range`, and `as_mixedmap_vma`; `VmaMixedMap::vm_insert_page` requires `VM_MIXEDMAP`; `VmaNew` mutates flags during `f_ops->mmap()` setup and can clear `VM_MAY*` permissions conditionally.
- Dependencies/integration: depends on `MmWithUser`, `Page`, and raw `vm_area_struct` bindings; designed to be used by mmap-capable drivers, including the `MiscDevice::mmap` hook.
- Risks/study notes: `update_flags` is only safe during initial setup; some flag changes are irreversible by design (`VM_MAYREAD/WRITE/EXEC` clears); `zap_vma_range` silently returns on overflow/out-of-bounds instead of reporting an error.
