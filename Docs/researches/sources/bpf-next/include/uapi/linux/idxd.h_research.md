# Research: sources/bpf-next/include/uapi/linux/idxd.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/idxd.h`
Purpose: Userspace ABI for Intel DSA/IAX accelerator descriptors, completion records, opcodes, flags, and driver status codes.
Important symbols: driver soft-error enum `idxd_scmd_stat`, descriptor flag macros `IDXD_OP_FLAG_*`, opcode enums `dsa_opcode`/`iax_opcode`, completion-status enums, and packed hardware-facing structs `dsa_hw_desc`, `iax_hw_desc`, `dsa_completion_record`, `iax_completion_record`.
Dependencies/integration: Includes `<linux/types.h>` only; intended for direct userspace submission/completion handling against accelerator work queues.
Risks/study notes: This file is highly hardware-layout-sensitive: packed structs, bitfields, unions, and volatile status bytes must match device expectations exactly. Descriptor unions multiplex many opcode-specific interpretations, so incorrect opcode/field pairing is a major correctness risk.
