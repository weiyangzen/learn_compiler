# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_sli.h

Source group: `group-002004-58cb2bb1fde9`
Grouped report: `Docs/researches/groups/group-002004-58cb2bb1fde9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_sli.h`
Purpose: firmware/SLI protocol definition header. It encodes the binary contract between driver and hardware/firmware: opcodes, bitfields, queue geometry constants, mailbox request/response layouts, CQE/EQE formats, statistics payloads, DCBX config structures, and command-specific flags.

Important symbols/configuration:
- Firmware command namespaces: `OCRDMA_SUBSYS_ROCE`, `OCRDMA_SUBSYS_COMMON`, `OCRDMA_SUBSYS_DCBX`, plus opcode enums.
- Queue and doorbell constants: `OCRDMA_*_OFFSET`, `OCRDMA_EQ_LEN`, `OCRDMA_MQ_LEN`, `OCRDMA_MQ_CQ_LEN`, page-size constants, `PAGES_4K_SPANNED`.
- Core wire structs: `ocrdma_mbx_hdr`, `ocrdma_mbx_rsp`, `ocrdma_mqe`, `ocrdma_pa`, `ocrdma_mcqe`, `ocrdma_eqe`, `ocrdma_cqe`.
- Resource command structs: create/destroy/query/modify for EQ, CQ, QP, SRQ, PD, LKEY/MR, AH table.
- Runtime protocol structures: `ocrdma_qp_params`, address-vector structs, stats response structs, DCBX config structs.

Dependencies:
- Pure header-level dependency on kernel integer/macros and whatever defines `BIT`, endian types, and packing attributes via surrounding includes.
- Consumed directly by `ocrdma_hw.h`/`ocrdma_hw.c`, and indirectly by most of the driver.

Integration role:
- This is the central ABI/binary-tooling reference for the driver. Every mailbox builder/parser in `ocrdma_hw.c` depends on these layouts and masks matching firmware exactly.
- It also defines resource limits and sizing assumptions used throughout init and verbs paths.

Risks:
- Extremely sensitive to packing, field width, and endian semantics; any accidental struct change would corrupt firmware communication.
- Several names/values are typo-prone (`OCRDMA_MODIFY_SRQ__LIMIT_MASK`, `OCRDMA_PKEY_IDNEX_SHIFT`, `ADDVERTISED`, `NEG_FAILD`) and suggest this file should be edited very cautiously.
- Some macros imply hardware-generation specialization; misuse across ASIC families could corrupt queue setup.

Study notes:
- Best studied as a protocol reference alongside the command builders in `ocrdma_hw.c`.
- Separate concepts mentally: mailbox transport headers, queue/CQE/EQE formats, per-resource command payloads, then stats/DCBX payloads.
