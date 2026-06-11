# Research: sources/bpf-next/security/integrity/ima/ima_kexec.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_kexec.c`
- Handles exporting the measurement list to a new kernel and restoring a previous list after soft reboot.
- Important symbols: `ima_add_kexec_buffer()` reserves a kexec segment sized from `ima_get_binary_runtime_size()` plus configurable extra memory; `ima_dump_measurement_list()` serializes current entries with an `ima_kexec_hdr`; `ima_kexec_post_load()` maps the segment so it can be updated at reboot time.
- `ima_measure_kexec_event()` records critical-data snapshots about segment size and measurement count during `kexec_load` and `kexec_execute`. `ima_load_kexec_buffer()` restores an inherited list through `ima_restore_measurement_list()`.
- `ima_validate_range()` sanity-checks inherited physical memory ranges, using `pfn_range_is_mapped()` on x86 or `page_is_ram()` elsewhere.
- Risks/study notes: buffer sizing/overflow handling is explicit but conservative; the kexec update path depends on reboot notification timing and skips crash kernels; the feature splits between `CONFIG_IMA_KEXEC` and `CONFIG_HAVE_IMA_KEXEC`.
