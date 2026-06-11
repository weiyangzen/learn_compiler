# Research: sources/bpf-next/drivers/of/kexec.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/kexec.c`
- Purpose: clones and rewrites the current FDT for the next kernel during kexec/kdump, including initrd, crash metadata, KHO handover metadata, RNG seeds, and IMA buffer handling.
- Important symbols/config: `of_kexec_alloc_and_setup_fdt()`, `fdt_find_and_del_mem_rsv()`, `do_get_kexec_buffer()`, `remove_ima_buffer()`, `setup_ima_buffer()`, `kho_add_chosen()`. Uses `FDT_EXTRA_SPACE` and `RNG_SEED_SIZE`.
- Dependencies/integration: built on `libfdt`, live `initial_boot_params`, memblock reservation semantics, `of_chosen`, IMA hooks, RNG APIs, and kexec image fields (`elf_load_addr`, `ima_buffer_*`, `kho.*`, crash ranges).
- Risks/study notes: correctness depends on removing stale memreserve entries for the current DT and prior initrd/IMA buffers; many `fdt_delprop` failures are tolerated only for `-FDT_ERR_NOTFOUND`; crash-mode logic appends multiple address-range properties and reserve entries that must stay in sync.
