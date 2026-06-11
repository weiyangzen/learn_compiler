# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_sanitize.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_sanitize.c`
Purpose: tests feature-gated sanitization that strips unsupported BTF layout metadata before object load.

Important symbols/configuration: custom raw `layout_btf` embeds a header, one `INT`, and two `btf_layout` entries. `test_btf_sanitize_layout()` fabricates a feature cache with `FEAT_BTF_LAYOUT = FEAT_MISSING`, installs it into `skel->obj`, then calls `bpf_object__sanitize_btf()` and checks that `layout_off/layout_len` are zeroed and string offsets compacted.

Dependencies/integration: uses libbpf internal feature-cache APIs from `bpf/libbpf_internal.h`, the `kfree_skb` skeleton only as a convenient `bpf_object`, and raw BTF creation/parsing.

Risks: depends on internal feature plumbing and sanitizer behavior, not just public API. The handcrafted raw layout must stay consistent with `struct btf_header` semantics.

Study notes: this is about loader-side adaptation to kernel capabilities, not kernel BTF behavior itself.
