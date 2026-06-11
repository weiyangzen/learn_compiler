# Research: sources/bpf-next/scripts/atomic/atomic-tbl.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/atomic/atomic-tbl.sh`
- Purpose: shared shell library for generating atomic API headers and Rust helpers from the declarative `atomics.tbl`.
- Important symbols: metadata predicates (`meta_has_ret`, `meta_has_acquire`, etc.), template lookup (`find_template*`), type/name generation (`gen_ret_type`, `gen_param*`, `gen_args`), documentation text helpers, and prototype expansion (`gen_proto*`).
- Dependencies/integration: sourced by all `scripts/atomic/gen-*` scripts. It assumes `ATOMICDIR` is set by the caller and uses shell templating files under `fallbacks/` and `kerneldoc/`.
- Risks/study notes: generation semantics are encoded compactly in single-letter `meta` values; understanding those helpers is prerequisite to understanding all produced atomic variants. Several functions rely on shell globals (`meta`, `atomic`) in subtle ways.
