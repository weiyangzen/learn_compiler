# Research: sources/bpf-next/arch/x86/lib/retpoline.S

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/lib/retpoline.S`
- Purpose: Central x86 speculation-mitigation thunk implementation: indirect-call/jump thunks, return thunks, SRSO/Retbleed/ITS mitigations, and call-depth tracking thunks.
- Important symbols: `POLINE`, `RETPOLINE`, `THUNK`, exported `__x86_indirect_thunk_*`, `__x86_return_thunk`, `entry_untrain_ret`, `call_depth_return_thunk`, mitigation-specific thunks such as `srso_*`, `retbleed_*`, and `its_return_thunk`.
- Dependencies/integration: Heavy use of `ALTERNATIVE*`, CPU feature bits, unwind annotations, objtool expectations, and compiler-generated `-mfunction-return=thunk-extern` sites.
- Risks/study notes: This file is ABI-like for the toolchain and objtool; comments explicitly warn that certain labels and layout constraints are semantically required. Alignment, cacheline placement, and exact opcode sequences are security-critical.
