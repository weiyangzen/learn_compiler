# Research: sources/bpftrace/tests/data/data_source.c

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/data/data_source.c`
- Purpose: canonical C fixture defining types, functions, iter structs, raw tracepoint stub, kfunc-like symbols, arrays, anon structs/unions, bitfields, and percpu globals used by BTF/DWARF/field-analysis tests.
- Key symbols: `Foo1`-`Foo4`, `Arrays`, `ArrayWithCompoundData`, `anon_structs`, iter wrapper structs, `func_1/2/3`, `func_arrays`, `func_anon_struct`, `bpf_iter_task*`, `bpf_map_sum_elem_count`, `__probestub_event_rt`, `tcp_shutdown`, `process_counts`.
- Integration/risk/study notes: this file is effectively an ABI fixture; layout, names, debug info, and symbol reachability are the test contract. `main()` intentionally references symbols so the compiler does not optimize them away.
