# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc4_qm_regs.h

Source group: `group-000999-cc638b7a681a`
Grouped report: `Docs/researches/groups/group-000999-cc638b7a681a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc4_qm_regs.h`
Auto-generated register address map for `TPC4_QM`, labeled `Prototype: QMAN`. It exposes queue-manager and command-processor register offsets only.

Important symbols/configuration:
- Global queue-manager control/status lives in `GLBL_*` registers: config, protection, error config, secure/non-secure props, status, and message enables.
- Producer queue state is grouped under `PQ_*` for 4 queues: base low/high, size, producer/consumer indices, config, ARUSER, and status.
- Completion queue state is under `CQ_*` for 5 queues: config, ARUSER, status, pointer low/high, transfer size, control, and IFIFO counts.
- Command processor and DMA/fence plumbing is under `CP_*`: message base addresses, LDMA offsets, fence read/count registers, current instruction pointers, barrier config, debug, and AXI user fields.
- Arbitration/backpressure is under `ARB_*`: weights, credits, master/slave routing, error state, and choice fullness.
- Tail registers include CGM/local-range/rate-limit/indirect-gateway/error-address controls.

Dependencies/integration role:
- Driver code can use these offsets to configure scheduling, queue memory, completion handling, DMA message emission, and arbitration for TPC4 work submission.
- The header itself has no dependency beyond the preprocessor; real meaning depends on field definitions elsewhere.

Risks:
- No bit layouts are provided, so register meaning must be sourced from companion definitions or programming code.
- Numerous replicated queue families (`PQ`, `CQ`, `CP`) raise indexing mistakes.
- Misspellings like `CHOISE` are hardware-header ABI and must be preserved.
- Secure/non-secure property registers suggest privilege-sensitive programming, but enforcement semantics are not visible here.

Study notes:
- The address ranges are clustered by subsystem, which makes it easier to map driver code to hardware responsibilities.
- `PQ`/`CQ`/`CP`/`ARB` naming gives a usable mental model even without field docs: submission, completion, command execution, and arbitration.
- Comparing with later TPC QM headers shows this is a template layout instantiated at a TPC4-specific base.
