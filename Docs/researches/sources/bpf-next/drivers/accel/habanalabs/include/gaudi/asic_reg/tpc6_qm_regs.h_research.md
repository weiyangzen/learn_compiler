# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc6_qm_regs.h

Source group: `group-000999-cc638b7a681a`
Grouped report: `Docs/researches/groups/group-000999-cc638b7a681a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc6_qm_regs.h`
Auto-generated `TPC6_QM` QMAN register map. It is the TPC6 instance of the same queue-manager layout seen for TPC4 and TPC5.

Important symbols/configuration:
- `GLBL_*` covers global configuration, protection, error handling, secure/non-secure properties, status, and message enables.
- `PQ_*` defines 4 producer queues; `CQ_*` defines 5 completion queues with pointers, sizes, control, and status.
- `CP_*` covers command-processor message buffers, LDMA offsets, fences, current instruction tracking, barriers, debug, and AXI user fields.
- `ARB_*` exposes arbitration configuration, credits, queue choice offsets, inflight limits, and error/status registers.
- Final registers manage CGM behavior, local range, read/write rate limiting, indirect APB gateway access, and global error address/data.

Dependencies/integration role:
- Supplies the instance-specific MMIO addresses for TPC6 queue submission/completion/arbitration logic.
- Likely paired with common queue-management code and separate field-definition headers.

Risks:
- No inline documentation exists for queue counts, valid bit values, or ordering rules.
- The presence of secure/non-secure and error-path registers implies correctness and privilege sensitivity that this file cannot validate.
- Instance layout sameness means incorrect header selection can silently target the wrong hardware window.

Study notes:
- Address base is `0xF88000`, preserving the +`0x400000` stride from TPC4/TPC5 QM.
- For ABI/tooling work, the key fact is stability of names and offsets; for behavior work, this header must be paired with code that interprets these registers.
