# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_meta.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_meta.c`
- Purpose/integration: large XDP-to-TC metadata propagation and dynptr/cloning regression suite.
- Key symbols/deps/risks: `META_SIZE`, `test_pass`, `smac_want`, `meta_want`, XDP programs `ing_xdp*`, many TC programs for pointer, dynptr read/write, offset, OOB, clone, and skb-helper preservation cases. The entire file is about ensuring `data_meta..data` survives helper-induced unclone/reallocation and stays readable/writable through multiple access APIs.
