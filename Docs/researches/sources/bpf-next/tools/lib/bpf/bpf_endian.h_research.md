# Research: sources/bpf-next/tools/lib/bpf/bpf_endian.h

Source group: `group-004424-da2203cce8d5`
Grouped report: `Docs/researches/groups/group-004424-da2203cce8d5_research.md`

## `sources/bpf-next/tools/lib/bpf/bpf_endian.h`
- Purpose: endian-conversion helpers usable from BPF programs and ordinary C code, implemented in terms of compiler byte-order macros rather than libc headers.
- Important symbols/configuration: byte-swap building blocks `___bpf_mvb`, `___bpf_swab16/32/64`; target-endian dispatch on `__BYTE_ORDER__`; public macros `bpf_htons`, `bpf_ntohs`, `bpf_htonl`, `bpf_ntohl`, `bpf_cpu_to_be64`, `bpf_be64_to_cpu`, each choosing constant-folded or builtin form with `__builtin_constant_p`.
- Dependencies: relies on `__u16/__u32/__u64` types being available through prior includes; relies on compiler-provided endianness defines and builtin bswap support.
- Integration role: shared utility for BPF-side packet/protocol manipulation where libc conversion helpers are unavailable or inappropriate, while remaining safe for host-side inclusion too.
- Risks: correctness depends on compiler endianness reporting, not libc; comments note LLVM BPF target has special `__builtin_bswapX()` semantics, so this header carefully abstracts that. Inclusion without fixed-width BPF integer typedefs will fail.
- Study notes: this file is intentionally tiny but important for dual host/BPF use. The split between `__bpf_*` internal primitives and public `bpf_*` constant-aware wrappers is the key design pattern.
