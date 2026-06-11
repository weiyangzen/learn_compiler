# Research: sources/bpf-next/arch/arm/kernel/tcm.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/tcm.c`
Initializes ARM TCM banks, remaps them to fixed `ITCM_OFFSET/DTCM_OFFSET`, copies linker-placed code/data into them, and later exposes remaining space through a `gen_pool` allocator. Core pieces are `setup_tcm_bank()`, the temporary undef-hook `tcm_hook`/`tcm_handler` for inaccessible CP15 TCM register reads, `tcm_init()`, and `setup_tcm_pool()`; it depends on linker symbols, CP15 register access, `iotable_init`, `request_resource`, and `genalloc`. Integration role is early-memory setup plus runtime TCM allocation; risks include hard size caps (`>32k` rejected), reliance on TrustZone/secure-world accessibility, and subtle copy direction/linker placement correctness around `__sdtcm_data`/`__dtcm_start` and `__sitcm_text`/`__itcm_start`.
