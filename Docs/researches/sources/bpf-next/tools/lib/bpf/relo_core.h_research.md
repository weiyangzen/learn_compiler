# Research: sources/bpf-next/tools/lib/bpf/relo_core.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/bpf/relo_core.h`
- Purpose: public/internal interface for CO-RE relocation support shared across libbpf and kernel-side consumers.
- Important symbols: `struct bpf_core_cand`, `bpf_core_cand_list`, `bpf_core_accessor`, `bpf_core_spec`, `bpf_core_relo_res`, and API entry points for compatibility/matching/spec parsing/patching.
- Configuration: `BPF_CORE_SPEC_MAX_LEN` caps accessor nesting and candidate raw spec depth at 64.
- Integration role: defines the data contract between candidate discovery, spec parsing/matching, relocation calculation, and instruction patching code.
- Risks/study notes: `bpf_core_spec` stores both high-level and raw access paths; `bpf_core_relo_res` includes mem-size adjustment metadata, so callers need to preserve more than just relocated immediate/offset values.
