# Research: sources/bpftrace/src/btf.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/btf.cpp`
- Purpose: implements the high-level BTF subsystem that loads kernel/module BTF, resolves types/fields/function signatures, dumps C definitions, and exposes AST pass support.
- Important symbols/configuration: `BTF::load_vmlinux_btf()`, `load_module_btfs()`, `c_def()`, `type_of()`, `get_stype()`, `resolve_args()`, `resolve_raw_tracepoint_args()`, `get_all_traceable_funcs()`, `get_kprobes_params()`, `resolve_fields()`, `CreateParseBTFPass()`.
- Dependencies/integration: wraps libbpf BTF APIs, uses `BPFtrace::structs` to materialize `SizedType`/record layouts, integrates with `ProbeMatcher` to determine relevant modules, and populates `enum_defs_` for later symbolication/formatting.
- Risks: behavior depends on kernel BTF availability and module BTF support; anonymous type naming is synthetic and object-name dependent; `c_def()` intentionally avoids multi-module conflict resolution; there is a suspicious `" unsigned"` normalization branch that rewrites via `" long"` logic and merits inspection.
- Study notes: raw tracepoint resolution uses multiple kernel-specific prefixes; char arrays are auto-promoted to strings for user ergonomics; function argument sizing is tied to `arch::Host::arguments()` and fentry argument packing assumptions.
