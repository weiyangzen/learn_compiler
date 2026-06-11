# Research: sources/bcc/tools/inject.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/inject.py`
- Purpose: generates an eBPF program that conditionally overrides kernel return values to inject failures when a specified call chain and predicate sequence is observed.
- Important symbols/config: `Tool.error_injection_mapping` maps modes (`kmalloc`, `bio`, `alloc_page`) to kernel “should_fail_*” hooks; `Probe` generates entry/exit/bottom probe code, tracks chain position with `pid_struct { curr_call, conds_met, stack[] }`, and expands a custom `STRCMP(...)` predicate helper.
- Dependencies/integration: BPF-side override uses `bpf_override_return`, so the target kernel must support `CONFIG_BPF_KPROBE_OVERRIDE`; only kprobes/kretprobes are used.
- Risks/study notes: parser/validator is intentionally minimal and accepts only simple identifier syntax plus balanced predicates; many correctness guarantees are encoded in generated stack bookkeeping, so recursive or malformed specs are the main study area.
