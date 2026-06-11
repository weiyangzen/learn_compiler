# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ref_tracking.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ref_tracking.c`
Purpose: exhaustive verifier tests for reference lifetime tracking across socket lookups, kfunc key references, tail calls, subprogs, stack spills, and pointer-derived helpers. Important symbols: `BPF_SK_LOOKUP(...)` macro, kfunc declarations plus `__kfunc_btf_root()` BTF hack, maps `map_array_48b`, `map_ringbuf`, `map_prog1_tc`, and many `__success`/`__failure` programs asserting exact verifier outcomes. Dependencies/integration: uses `bpf_sk_lookup_tcp`, `bpf_skc_lookup_tcp`, `bpf_sk_release`, key kfuncs, ringbuf helpers, tail calls, and verifier metadata from `bpf_misc.h`; this file is a high-coverage verifier regression suite rather than functional datapath code. Risks/study notes: very brittle to verifier type-state wording and helper semantics; especially study how references become invalid through stack storage, double release, tail calls, pointer conversions (`bpf_tcp_sock`, `bpf_sk_fullsock`, `bpf_get_listener_sock`, `bpf_skc_to_tcp_sock`), and helper classes that are forbidden while a ref is live (`LD_ABS`/`LD_IND`).
