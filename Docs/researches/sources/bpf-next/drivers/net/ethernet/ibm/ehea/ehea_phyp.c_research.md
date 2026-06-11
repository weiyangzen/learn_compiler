# Research: sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_phyp.c

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_phyp.c`
Hypervisor-call implementation layer for eHEA.

- Purpose: wraps pSeries `plpar_hcall_*` APIs, adds retry-on-long-busy behavior, logs failures, and encodes/decodes eHEA-specific HCALL argument/result bitfields.
- Important symbols: `ehea_plpar_hcall_norets`, `ehea_plpar_hcall9`, `ehea_h_alloc_resource_{qp,cq,eq,mr}`, `ehea_h_modify/query_*`, `ehea_h_register_rpage*`, `ehea_h_reg_dereg_bcmc`, `ehea_h_reset_events`, `ehea_h_error_data`.
- Dependencies: `asm/hvcall.h`, `ehea_phyp.h`, `ehea_hw.h`, and platform hypervisor semantics (`H_SUCCESS`, `H_BUSY`, `H_AUTHORITY`, long-busy helpers).
- Integration role: strict firmware ABI layer used by queue/resource management and port control code.
- Risks:
  - Error logging intentionally suppresses some `H_AUTHORITY` cases; debugging policy is encoded here, not at call sites.
  - Queue sizing is converted through `get_order_of_qentries()`, so callers must honor the expected “`2^n - 1`” style sizes.
- Study notes: resource allocation returns both firmware handles and derived runtime parameters such as actual queue depth, page counts, LIOBNs, and mapped EPAs.
