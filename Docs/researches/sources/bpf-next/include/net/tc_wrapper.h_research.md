# Research: sources/bpf-next/include/net/tc_wrapper.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_wrapper.h`
Purpose: retpoline-mitigation wrapper for tc action/filter indirect calls, with fast-path direct dispatch for built-in implementations. Important symbols: `tc_act()`, `tc_classify()`, `tc_wrapper_init()`, static keys `tc_skip_wrapper_act/cls`, and the `TC_INDIRECT_*_DECLARE` sets. Dependencies/integration: depends on build-time `CONFIG_MITIGATION_RETPOLINE`, per-feature `IS_BUILTIN()`, x86 CPU feature detection, and the tc classifier/action registration landscape. Risks/study notes: behavior flips by architecture and config; performance analysis should check whether wrappers are bypassed via static keys or via direct special-casing of common built-ins.
