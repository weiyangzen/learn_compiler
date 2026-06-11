# Research: sources/bpf-next/include/hyperv/hvhdk.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/hyperv/hvhdk.h`
Higher-level Hyper-V host/root-partition development kit header built on `hvhdk_mini.h` and `hvgdk.h`. It defines stats pages, VP register pages, partition-creation properties, synthetic processor feature exposure, port/connection/SynIC state, VP state mapping/get-set APIs, intercept message formats, scheduler messages, dispatch-VP input/output, and sparse SPA host-access operations. Risks/study notes: many structs are hypercall payloads or mapped shared-memory pages with exact packing/alignment requirements, and several static assertions/size couplings show that layout is critical.
