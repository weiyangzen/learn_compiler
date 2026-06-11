# Research: sources/bpf-next/include/hyperv/hvgdk_ext.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/hyperv/hvgdk_ext.h`
Hyper-V extended guest hypercall additions layered on `hvgdk_mini.h`. Important pieces are extended hypercall IDs (`QUERY_CAPABILITIES`, `MEMORY_HEAT_HINT`), capability flags, heat-hint enums, the page-size-derived `HV_MEMORY_HINT_MAX_GPA_PAGE_RANGES`, and the packed `hv_memory_hint` payload using `union hv_gpa_page_range`. Study note: the page-fit macro hard-codes hypercall buffer budgeting, so any struct-size change is ABI-sensitive.
