# Research: sources/bpf-next/scripts/basic/Makefile

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/basic/Makefile`
- Purpose: kbuild rules for core early host utilities in `scripts/basic`, primarily `fixdep` and generated support artifacts.
- Important configuration: `hostprogs-always-y += fixdep`; `randstruct.seed` is generated before plugin/Clang randstruct consumers; `integer-wrap.h` is touched when ignore list changes to force rebuilds.
- Dependencies/integration: hooks into generated files under `include/generated/` and uses `scripts/gen-randstruct-seed.sh`.
- Risks/study notes: this is bootstrap-critical: `fixdep` must exist very early in the build, and the generated stamp-like targets intentionally trigger wider rebuilds when sanitizer-related inputs change.
