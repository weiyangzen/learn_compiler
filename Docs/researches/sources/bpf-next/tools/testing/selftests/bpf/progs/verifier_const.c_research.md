# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_const.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_const.c`
- Purpose: checks verifier protection of `.rodata` globals against helper-mediated writes, while allowing `.bss` and `.data`.
- Important symbols/config: globals `foo` (`const volatile`), `bar`, `bart`; `tcx1-6` cover `bpf_strtol` and `bpf_check_mtu`; `write_fixed` and `write_dyn` feed `tcx7` and `bprm` to test direct and variable-length writes into rodata.
- Dependencies/integration: uses TC ingress and LSM program types; relies on global-data-to-map lowering done by libbpf/loader.
- Risks/study notes: the verifier sees global sections as map-backed memory with section-specific mutability. The interesting part is that “unknown register” and helper copy paths still preserve the rodata write ban.
