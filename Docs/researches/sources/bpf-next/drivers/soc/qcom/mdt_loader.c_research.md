# Research: sources/bpf-next/drivers/soc/qcom/mdt_loader.c

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/mdt_loader.c`
- Shared Qualcomm firmware loader for MDT/MBN images. It validates a 32-bit ELF header, extracts the metadata/hash block needed by SCM authentication, and loads PT_LOAD segments into caller-supplied memory, including split `.bXX` segment files.
- Important symbols: `mdt_header_valid()`, `mdt_phdr_loadable()`, `qcom_mdt_get_size()`, `qcom_mdt_read_metadata()`, `qcom_mdt_load_no_init()`, `qcom_mdt_load()`, `qcom_mdt_pas_load()`, and internal `__qcom_mdt_pas_init()`.
- Dependencies/integration: Linux firmware API, ELF types, and Qualcomm SCM PAS hooks (`qcom_scm_pas_init_image()`, `qcom_scm_pas_mem_setup()`). Callers use `qcom_mdt_get_size()` to size memory, then `qcom_mdt_load*()` to initialize PAS metadata and copy segments into the allocated region.
- The loader handles two packaging styles: monolithic MDT files containing segment payloads inline, and split firmware where payloads live in `.bXX` files. `qcom_mdt_bins_are_split()` decides whether a segment must be fetched from a separate file.
- Risks/study notes: address/range safety is explicit but only within the visible ELF metadata; bad firmware can still fail late at SCM or when segment bounds exceed caller memory. Authentication is only initialized here; segment authentication is expected elsewhere in the PAS flow. The code assumes 32-bit ELF (`elf32_*`) and Qualcomm-specific program-header flags.
