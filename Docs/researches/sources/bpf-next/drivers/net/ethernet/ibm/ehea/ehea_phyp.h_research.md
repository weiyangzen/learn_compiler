# Research: sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_phyp.h

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_phyp.h`
Hypervisor ABI header: control-block layouts, bitfield macros, event definitions, and HCALL prototypes.

- Purpose: documents the eHEA pHyp interface in C form.
- Important symbols: event masks/codes (`NEQE_*`, `NELR_*`, `EHEA_EC_*`), QP control register bits (`H_QP_CR_*`), port control block IDs (`H_PORT_CB0..7`), speed enums (`H_SPEED_*`), selection masks, `hcp_epas_ctor/dtor`.
- Key structs: `hcp_modify_qp_cb0/cb1`, `hcp_query_ehea`, `hcp_ehea_port_cb0..cb7`.
- Dependencies: Linux delay API, hypervisor headers, and eHEA core/hardware headers.
- Integration role: shared ABI contract for `ehea_phyp.c` and higher-level driver code that fills/query CBs.
- Risks: these control blocks must match firmware layout exactly; any packing/alignment mismatch would be catastrophic. `hcp_epas_ctor()` assumes `ioremap()` plus page-offset adjustment is sufficient for EPA mapping.
- Study notes: most selection masks are “IBM bit numbering” via `EHEA_BMASK_IBM`, so reading call sites requires translating from documentation bit ranges.
