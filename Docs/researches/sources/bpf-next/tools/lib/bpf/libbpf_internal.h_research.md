# Research: sources/bpf-next/tools/lib/bpf/libbpf_internal.h

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/libbpf_internal.h`
- Purpose: internal-only backbone header for logging, compatibility shims, option validation, feature probing, BTF/BTF.ext handling, FD/syscall helpers, and ELF/BTF utility declarations.
- Important symbols/configuration: poison pragmas against kernel-only typedefs and `reallocarray`, symbol-versioning macros (`DEFAULT_VERSION`, `COMPAT_VERSION`), logging macros (`pr_warn`, `pr_info`, `pr_debug`), `struct bpf_link`, `libbpf_reallocarray`, `libbpf_validate_opts`, `OPTS_*` helpers, `enum kern_feature_id`, `struct kern_feature_cache`, BTF.ext structs/iterators, and error adapters (`libbpf_err*`).
- Dependencies: uses libelf, Linux headers, `relo_core.h`, `libbpf.h`, and `btf.h`.
- Integration role: this is the internal contract used by implementation files; it centralizes repeated patterns like ABI-safe option parsing, endian swapping, FD hygiene, feature caches, and BTF section traversal.
- Risks: many helpers encode subtle invariants. `OPTS_VALID` rejects non-zero unknown bytes; endian helpers assume correct section typing; FD helpers close/dup descriptors; internal APIs are not stable for external users.
- Study notes: especially important for understanding how libbpf preserves forward compatibility (`sz` validation), how shared/static symbol versioning differs, and how BTF/BTF.ext records are traversed and rewritten.
