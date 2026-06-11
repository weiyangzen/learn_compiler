# Research: sources/bpf-next/arch/powerpc/include/asm/hvsi.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/hvsi.h`
- Purpose: Hypervisor Virtual Serial Interface packet definitions and library-private state.
- Important symbols: packet type/verb constants, modem-control bits, packed structs `hvsi_header`, `hvsi_data`, `hvsi_control`, `hvsi_query`, `hvsi_query_response`; runtime state `struct hvsi_priv`; library entry points `hvsilib_*`.
- Dependencies/integration: couples hvc serial frontends to firmware get/put-char callbacks and tty state.
- Risks/study notes: packet structs are packed protocol ABI. `hvsi_priv` mixes protocol state, tty linkage, and transport callbacks, so it is the key runtime object to trace.
