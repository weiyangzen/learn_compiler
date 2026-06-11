# Research: sources/bpf-next/arch/x86/include/asm/olpc_ofw.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/olpc_ofw.h`
- Purpose: interface to OLPC Open Firmware presence detection and call-in support.
- Key symbols/config: `OLPC_OFW_PDE_NR`, `OLPC_OFW_SIG`, `olpc_ofw()` macro, `__olpc_ofw()`, detection/setup helpers, `olpc_dt_build_devicetree()`.
- Dependencies/integration: firmware bridge for OFW calls and page-table mapping of OFW memory.
- Risks: OFW invocation uses raw argument/result arrays and assumes firmware lives in a specific mapped area; all helpers stub out when `CONFIG_OLPC` is off.
- Study notes: the PDE index/signature constants hint at low-level firmware residency assumptions.
