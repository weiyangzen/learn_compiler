# Research: sources/bpf-next/arch/s390/kernel/vmcore_info.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vmcore_info.c`
- Adds s390-specific data to vmcoreinfo for crash dump consumers.
- Publishes symbols and values such as `lowcore_ptr`, `high_memory`, `SAMODE31`, `EAMODE31`, identity base, KASLR offsets, and writes the vmcoreinfo note physical address into absolute lowcore.
- Integration role: used during crash dump setup so makedumpfile/crash tools can interpret s390 memory layout.
- Risks/study notes: values are tooling-facing ABI; absolute lowcore write is architecture-specific and required for dump readers.
