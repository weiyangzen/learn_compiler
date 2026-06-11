# Research: sources/bpf-next/arch/s390/kernel/early_printk.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/early_printk.c`
- Very small early-console bridge for SCLP line/vt220 output.
- `register_early_console()` registers a boot console only if SCLP output capability exists, and `setup_early_printk()` honors `earlyprintk` or `earlyprintk=sclp`; integration role is supporting early panic/setup output before the full console stack is up.
