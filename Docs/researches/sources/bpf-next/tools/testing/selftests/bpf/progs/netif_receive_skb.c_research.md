# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/netif_receive_skb.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/netif_receive_skb.c`
Purpose: broad `bpf_snprintf_btf()` formatting test suite, attached to `tp_btf/netif_receive_skb`. Key pieces are `strdata`, `ret/num_subtests/ran_subtests/skip`, helper `__strncmp`, and the `TEST_BTF` macros that build type-specific expected strings across scalars, enums, structs, arrays, bitfields, and bad-pointer cases. Dependencies are `btf_ptr.h`, `bpf_core_type_id_kernel`, and compiler support for `__builtin_btf_type_id`; risk is high brittleness to formatting changes by design.
