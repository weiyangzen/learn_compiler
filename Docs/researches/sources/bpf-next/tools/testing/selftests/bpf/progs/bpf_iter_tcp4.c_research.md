# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_tcp4.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_tcp4.c`
Proc-like TCPv4 socket iterator that converts jiffies to user clock ticks, distinguishes established/timewait/request sockets, reads inode numbers, and prints status/queues/timers/cwnd info. Integration role is deep TCP iterator ABI coverage; risk is direct struct-layout dependence and proc-format emulation complexity.
