# Research: sources/bpf-next/drivers/net/fddi/skfp/h/fddimib.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/fddimib.h`
- Purpose/integration: defines the in-memory FDDI MIB schema stored inside `smc->mib`, including SMT, MAC, PATH, PORT, private ESS/SBA, and statistics/OID constants.
- Important symbols/deps: `struct fddi_mib` nests `m[NUMMACS]`, `a[NUMPATHS]`, and `p[NUMPHYS]`; enums like `MIB_PATH_*`, `MIB_SMT_STASTA_*`, PMD classes, and OID constants are referenced directly by CFM/ECM/ESS/FORMAC code.
- Risks/study notes: this is both protocol model and live driver state, so many fields are mutated asynchronously by different modules; array sizes are compile-time topology dependent; several “private” fields are consumed by implementation logic, not just management interfaces.
