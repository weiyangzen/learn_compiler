# Research: sources/bcc/examples/cpp/SkLocalStorageIterator.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/SkLocalStorageIterator.cc`
- Purpose: demonstrates BPF iterator support over a socket local storage map.
- Important symbols/deps: embedded BPF defines the iterator context struct manually, uses `BPF_SK_STORAGE` and `BPF_ITER(bpf_sk_storage_map)` to emit `info_t` records via `bpf_seq_write`; userspace creates sockets, populates storage, loads the iterator program, attaches with `bcc_iter_attach`, then reads binary records from the iterator FD.
- Integration/risk/study: tightly coupled to kernel iterator ABI and local-storage support; manual record-buffer handling with `leftover` is the main implementation detail to inspect.
