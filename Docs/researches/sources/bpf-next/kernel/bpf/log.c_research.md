# Research: sources/bpf-next/kernel/bpf/log.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/log.c`
- Verifier/logging core for eBPF: validates user log attributes, writes verifier output to fixed or ring-style user buffers, supports kernel-only logging, and finalizes/rotates logs before returning results.
- Key symbols: `bpf_vlog_init()`, `bpf_verifier_vlog()`, `bpf_vlog_reset()`, `bpf_vlog_finalize()`, `bpf_log_attr_*()`, `verbose_linfo()`, `reg_type_str()`, `print_verifier_state()`. It depends on verifier state/BTF helpers (`bpf_find_linfo`, `btf_name_by_offset`, register/tnum helpers) and user copy APIs.
- Risks/study notes: heavy user-memory interaction (`copy_to_user`, `copy_from_user`, `put_user`) can null `ubuf` on fault and change later behavior; wraparound/final rotation logic is subtle and preserves `len_max` independently of current window; register/string printers encode verifier semantics and are ABI-visible in practice to tooling that parses verifier output.
