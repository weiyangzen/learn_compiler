# Research: sources/bpf-next/tools/lib/bpf/features.c

Source group: `group-004426-c2070cc53dfd`
Grouped report: `Docs/researches/groups/group-004426-c2070cc53dfd_research.md`

## `sources/bpf-next/tools/lib/bpf/features.c`
- Purpose: runtime kernel feature detection for libbpf, implemented as active probes that attempt minimal BPF/BTF operations and cache the result.
- Important symbols: each `probe_*()` function targets one kernel capability; `feature_probes[]` binds `enum kern_feature_id` to description/probe; `feat_supported()` lazily evaluates and caches support in `struct kern_feature_cache`. `probe_fd()` normalizes “valid FD means success.”
- Dependencies/configuration: depends on libbpf syscall wrappers (`bpf_prog_load`, `bpf_map_create`, `bpf_link_create`, `libbpf__load_raw_btf`, `probe_sys_bpf_ext`, etc.), BPF instruction macros, and token-aware opts (`token_fd`, `BPF_F_TOKEN_FD`). Some probes are arch-specific, e.g. `probe_uprobe_syscall()` is only real on `__x86_64__`.
- Integration role: central capability gate for higher-level libbpf behavior. Instead of kernel-version checks, callers can branch on actual support for names, BTF kinds, links, helpers, syscall attrs, and verifier behavior.
- Risks: probes can produce false negatives under restricted environments, missing capabilities, or token limitations even if the kernel feature exists. Several probes infer support from specific errno/log-message behavior, so they are sensitive to kernel-side error-path changes. The cache treats probe errors as “missing.”
- Study notes: most probes are intentionally tiny and self-cleaning. The pattern is “construct minimal valid object exercising one field/helper, call kernel, interpret success or specific failure.” The `feature_probes[]` table is the map to read first when tracing which higher-level feature flag corresponds to which kernel mechanism.
