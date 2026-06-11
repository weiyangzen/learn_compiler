# Research: sources/bpf-next/arch/parisc/kernel/syscall.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/syscall.S`
- Purpose/integration: Core syscall entry/gateway-page implementation, including privileged gateway-page layout, traced vs non-traced syscall entry, compat/native syscall table dispatch, and “light-weight syscall” atomic primitives used from userspace.
- Key symbols/deps/risks/study notes: fixed offsets matter: `lws_entry` at `0xb0`, `set_thread_pointer` at `0xe0`, `linux_gateway_entry` at `0x100`; tables `lws_table`, `sys_call_table`, `sys_call_table64`, and lock array `lws_lock_start` are ABI-critical. Highest-risk areas are the duplicated trace/non-trace entry paths that must stay in sync, the execute-only gateway constraints, and the large body of inline atomic LWS code with exception-table recovery and user/kernel privilege transitions.
