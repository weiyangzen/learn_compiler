# Research: sources/bpf-next/arch/powerpc/sysdev/xics/icp-opal.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xics/icp-opal.c`
- Purpose: OPAL-based ICP fallback implementation.
- Key symbols/config: `opal_int_get_xirr()`, `opal_int_eoi()`, `opal_int_set_cppr()`, `opal_int_set_mfrr()` wrappers, IPI helpers, and `icp_opal_ops`.
- Dependencies/integration/risks: depends on OPAL firmware and KVM host-IPI helpers; visible comments note a semantic mismatch where OPAL XIVE cannot implement “IPI only, no externals” CPPR behavior exactly.
