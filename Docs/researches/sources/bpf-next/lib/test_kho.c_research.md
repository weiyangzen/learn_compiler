# Research: sources/bpf-next/lib/test_kho.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_kho.c`
- Purpose: test module for Kexec Handover (KHO) persistence by generating random folio-backed data, preserving it across handover, serializing metadata into an FDT subtree, then restoring and checksum-validating it on the next boot.
- Important symbols: `struct kho_test_state`, `kho_test_preserve_data()`, `kho_test_prepare_fdt()`, `kho_test_generate_data()`, `kho_test_save()`, `kho_test_restore_data()`, `kho_test_restore()`, module param `max_mem`.
- Dependencies/config: KHO core APIs (`kho_preserve_*`, `kho_restore_*`, `kho_add_subtree`, `kho_retrieve_subtree`, `kho_remove_subtree`), libfdt, checksum API, folio/vmalloc allocators.
- Integration role: end-to-end validation that preserved memory and vmalloc metadata survive handover and are discoverable through a named FDT subtree.
- Risks/study notes: cleanup assumes save-mode state exists; if restore path returns early, exit behavior depends on how the module is used. The stored `folios_info` encodes physical address plus order in low bits.
