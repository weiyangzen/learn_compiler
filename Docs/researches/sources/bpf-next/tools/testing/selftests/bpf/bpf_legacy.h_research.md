# Research: sources/bpf-next/tools/testing/selftests/bpf/bpf_legacy.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_legacy.h`
- Purpose: compatibility wrappers for classic packet-access builtins (`BPF_LD_ABS` / `BPF_LD_IND`) across GCC and Clang.
- Important symbols: `load_byte`, `load_half`, `load_word`.
- Dependencies/integration: GCC path maps to `__builtin_bpf_*`; Clang path declares LLVM builtins by asm name.
- Risks/study notes: intentionally tiny, but compiler-dependent. The skb argument is ignored in the GCC builtin mapping.
