# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cpt_common.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cpt_common.h`
- Purpose: shared CPT constants, register address macros, mailbox definitions, and raw CSR accessors.
- Important symbols/config: PCI device IDs, feature flags (`CPT_FLAG_*`), mailbox opcodes/timeouts, PF/VF register offset macros, `enum vftype`, `enum cpt_mbox_opcode`, `struct cpt_mbox`, and `cpt_{read,write}_csr64`.
- Dependencies/integration/risk: includes PCI and byteorder headers plus `cpt_hw_types.h`, which also includes this header, so the include guards intentionally break the cycle. Register macros encode large sparse BAR layouts; any wrong `(a,b,c)` usage will hit unrelated hardware state.
