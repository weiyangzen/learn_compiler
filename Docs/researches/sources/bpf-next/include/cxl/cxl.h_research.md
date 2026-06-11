# Research: sources/bpf-next/include/cxl/cxl.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/cxl/cxl.h`
Core CXL internal type definitions: device type enum, parsed register block groups (`cxl_regs`), register maps, DPA performance/partition descriptors, and `cxl_dev_state` with mailbox/features embedding. It depends on node/ioport resources and mailbox/features headers; integration role is the base state object for CXL mem/type-2 drivers. Risks are packed register-map assumptions, embedded-state allocation via `devm_cxl_dev_state_create()`, and config-gated `cxlfs`.
