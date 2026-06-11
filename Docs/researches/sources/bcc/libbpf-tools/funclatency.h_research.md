# Research: sources/bcc/libbpf-tools/funclatency.h

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/funclatency.h`
Small shared ABI header between user space and BPF side. It defines histogram sizing (`MAX_SLOTS`), an apparently unused `MAX_PIDS`, and the `enum units` contract (`NSEC`, `USEC`, `MSEC`) that user space writes into rodata and the BPF side is expected to interpret consistently. Main study point is that these constants shape histogram width and unit labeling across the tool.
