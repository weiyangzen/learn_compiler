# Research: sources/bpf-next/arch/s390/include/asm/appldata.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/appldata.h`
Purpose/role: defines the DIAG `0xDC` parameter block and a convenience inline for issuing application data diagnose calls under z/VM. Important symbols are `struct appldata_parameter_list`, `struct appldata_product_id`, and `appldata_asm()`.

Dependencies/integration: depends on `machine_is_vm()`, `virt_to_phys()`, and diagnose statistics via `diag_stat_inc(DIAG_STAT_X0DC)`. Study note: the helper populates physical addresses into a packed on-wire structure; on non-VM it returns `-EOPNOTSUPP` immediately.
