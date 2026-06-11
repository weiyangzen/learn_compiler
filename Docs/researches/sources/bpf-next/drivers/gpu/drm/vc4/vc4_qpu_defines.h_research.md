# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_qpu_defines.h

Source group: `group-001821-8103c694ff4e`
Grouped report: `Docs/researches/groups/group-001821-8103c694ff4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_qpu_defines.h`
- Purpose: declarative encoding header for VC4 QPU instructions, operands, signals, muxes, conditions, pack/unpack modes, and 64-bit instruction bit positions.
- Important symbols/deps: enums `qpu_op_add`, `qpu_op_mul`, `qpu_raddr`, `qpu_waddr`, `qpu_sig_bits`, `qpu_mux`, `qpu_cond`, pack/unpack enums, plus `QPU_MASK`, `QPU_GET_FIELD`, and all `*_SHIFT`/`*_MASK` definitions used by assemblers/disassemblers.
- Risks/study notes: there are no safety helpers here beyond field extraction; consumers must understand mutually exclusive encoding modes such as ALU vs branch, `QPU_PM` changing pack semantics, and small-immediate vs `raddr_b`.
