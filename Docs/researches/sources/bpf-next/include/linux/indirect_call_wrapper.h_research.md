# Research: sources/bpf-next/include/linux/indirect_call_wrapper.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/indirect_call_wrapper.h`
Purpose: retpoline-aware wrappers that optimize indirect calls when a small set of direct targets is known.  
Important symbols: `INDIRECT_CALL_{1..4}`, `INDIRECT_CALL_INET`, `INDIRECT_CALLABLE_*`, and export helpers.  
Dependencies/integration: behavior changes with `CONFIG_MITIGATION_RETPOLINE`, `CONFIG_INET`, and `CONFIG_IPV6`; used in hot paths to reduce indirect-call overhead.  
Risks/study notes: function ordering in macros matters for branch prediction and fast-path selection; fallback semantics differ depending on config.
