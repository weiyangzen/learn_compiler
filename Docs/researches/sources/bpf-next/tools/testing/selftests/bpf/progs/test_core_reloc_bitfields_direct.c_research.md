# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_bitfields_direct.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_bitfields_direct.c`
Direct-access CO-RE bitfield test using `BPF_CORE_READ_BITFIELD()`. It reads unsigned, signed, and ordinary fields from a synthetic input blob into plain integer outputs, so the study value is relocatable bitfield extraction without probe helpers.
