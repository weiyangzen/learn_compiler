# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/prctl.h

Source group: `group-004542-5cd9263853a9`
Grouped report: `Docs/researches/groups/group-004542-5cd9263853a9_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/prctl.h`
- Purpose: exhaustive `prctl(2)` command and flag header covering process behavior, privilege/capability controls, architecture-specific execution state, speculation mitigations, memory policy, syscall dispatch, CFI/shadow stack, and other per-thread/process settings.
- Important symbols/configuration: `PR_SET_*`/`PR_GET_*` command numbers, `struct prctl_mm_map` for `PR_SET_MM_MAP`, and many feature-specific sub-flags such as `PR_SPEC_*`, `PR_MTE_*`, `PR_SCHED_CORE_*`, `PR_MDWE_*`, `PR_SHADOW_STACK_*`, `PR_CFI_*`.
- Dependencies: includes `linux/types.h`; uses `_BITUL` near the end, so consuming build context needs the macro available through prior headers.
- Integration role: key symbol table for syscall decoders and any userspace manipulating advanced process controls; the breadth of commands makes this a high-value beautifier header.
- Risks: commands are heterogeneous and architecture-conditional in practice even when always defined here. Many sub-APIs reuse bitfields with command-specific meaning, and some controls are write-once/lock-like or explicitly documented as restore/debug-only.
- Study notes: best read as clusters: core process identity/dumpability, capability/security controls, arch vector/tag/pointer-auth controls, scheduler/speculation controls, memory-management knobs, and new hardening controls like MDWE, shadow stack, and CFI.
