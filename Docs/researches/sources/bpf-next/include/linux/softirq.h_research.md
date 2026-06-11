# Research: sources/bpf-next/include/linux/softirq.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/softirq.h`
This file is only a wrapper include of `<linux/interrupt.h>`, effectively providing a compatibility/aggregation entry point rather than its own API. There are no symbols declared here, so any softirq-relevant semantics live in the included interrupt header. Study note: if code includes `softirq.h`, this subset gives no local definitions to inspect.
