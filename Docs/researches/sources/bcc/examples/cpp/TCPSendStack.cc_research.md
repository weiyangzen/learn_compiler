# Research: sources/bcc/examples/cpp/TCPSendStack.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/TCPSendStack.cc`
- Purpose: summarizes stack traces for `tcp_sendmsg` call sites.
- Important symbols/deps: BPF uses `BPF_STACK_TRACE` and `BPF_HASH(counts, struct stack_key_t, uint64_t)` with both kernel and user stack IDs; userspace detaches after a timed run, sorts counts, resolves symbols through the stack table, and reports lost stacks.
- Integration/risk/study: highlights BCC stack-trace dedup workflow; stack-ID errors and table collisions are expected operational cases, so the lost-stack accounting is an important study point.
