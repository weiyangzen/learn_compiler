# Research: sources/bpf-next/drivers/remoteproc/remoteproc_elf_loader.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/remoteproc_elf_loader.c`
- Default ELF firmware implementation for remoteproc: validates ELF images, loads PT_LOAD segments into mapped device memory, locates `.resource_table`, and finds the loaded table in device memory.
- Important symbols: `rproc_elf_sanity_check()`, `rproc_elf_get_boot_addr()`, `rproc_elf_load_segments()`, internal `find_table()`, `rproc_elf_load_rsc_table()`, and `rproc_elf_find_loaded_rsc_table()`.
- Dependencies: `remoteproc_elf_helpers.h`, firmware API, ELF headers, and `rproc_da_to_va()` / `rproc_u64_fit_in_size_t()` from internal/core code.
- Integration role: installed as default ops by `rproc_alloc_ops()` when a platform driver does not provide custom `.load/.parse_fw/.find_loaded_rsc_table/.sanity_check/.get_boot_addr`.
- Risks: segment loading only works when DA translation is already established via carveouts or platform `da_to_va`; `.resource_table` discovery trusts section-name strings from the firmware and performs only structural checks, not semantic policy checks.
- Study notes: the loader is deliberately minimal: it does not relocate, does not interpret sections beyond `.resource_table`, and treats program-header `p_paddr` as the device load address contract.
