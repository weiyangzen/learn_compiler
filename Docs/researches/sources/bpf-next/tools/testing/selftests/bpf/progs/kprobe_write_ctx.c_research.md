# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_write_ctx.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_write_ctx.c`
Purpose: x86-specific context-mutability tests. It writes `ctx->ax` in `kprobe` and `kprobe.multi`, provides a dummy kprobe, and a `?freplace` program writing `regs->di`; a no-op fentry target is included for attach plumbing. Risk focus is architecture-specific pt_regs writeability.
