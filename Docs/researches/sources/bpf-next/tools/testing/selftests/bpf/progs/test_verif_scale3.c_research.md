# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_verif_scale3.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_verif_scale3.c`
- Purpose/integration: scale variant with larger header window (`nh_off = 32`) to further increase verifier work per iteration.
- Key symbols/deps/risks: same macro-expanded 90-call structure as scale1, but larger direct packet range means more state/bounds pressure.
