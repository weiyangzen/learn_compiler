# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_autosize.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_autosize.c`
CO-RE autosizing test for field reads/writes across differing source/target integer sizes and signedness. It defines synthetic layouts (`___samesize`, `___downsize`, `___signed`, `___real`), reads/writes them through CO-RE, and uses `bpf_core_field_size()` plus endian-aware `bpf_core_read_int`; the study focus is which size/sign conversions libbpf relocations allow.
