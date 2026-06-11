# Research: sources/bcc/tools/ppchcalls.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/ppchcalls.py`
Purpose: PowerPC hypercall tracer summarizing counts or latency, optionally by process, failures, errno, or a specific hcall. Important symbols: large `hcall_table`, `handle_errno()`, generated raw-tracepoint BPF on `hcall_entry`/`hcall_exit`, and two print paths `print_ppc_count_stats()` / `ppc_print_latency_stats()`. Dependencies/integration: PowerPC-specific raw tracepoints and hypercall opcode taxonomy; CLI can emit the generated BPF with filters compiled in. Risks/study notes: filtering precedence is subtle (`pid` vs `tid`, failures vs errno); latency mode needs matching entry/exit and uses `start` keyed by full `pid_tgid`; the huge opcode table is core ABI knowledge for this tool.
