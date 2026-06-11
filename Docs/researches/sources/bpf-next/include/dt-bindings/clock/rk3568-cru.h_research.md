# Research: sources/bpf-next/include/dt-bindings/clock/rk3568-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3568-cru.h`
Broad RK3568 clock/reset binding with separate PMUCRU clocks, main CRU clocks, SCMI clock IDs, and soft-reset banks. Important structure is the split between PMU vs main CRU, plus a third SCMI namespace for firmware-controlled CPU/GPU/NPU clocks; integration depends on using the correct provider/namespace, and the main risk is crossing those domains accidentally.
