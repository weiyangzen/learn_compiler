# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/core_kern.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/core_kern.c`
Purpose: broad CO-RE/BTF runtime test covering tracepoints, fentry/fexit, dead-code relocations, jhash use, and type-existence checks. Key symbols are array maps `array1`/`array2`, helper `randmap()`, program trio `tp_xdp_devmap_xmit_multi`/`fentry_eth_type_trans`/`fexit_eth_type_trans`, TC program `balancer_ingress`, and `core_relo_proto()` with `proto_out[]`; integration depends on `vmlinux.h`, `test_jhash.h`, and CO-RE builtins, and study notes should focus on deliberate dead relocations under `never`, prototype typedef existence, and heavy loop unrolling for relocation density.
