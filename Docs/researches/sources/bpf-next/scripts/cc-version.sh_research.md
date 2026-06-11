# Research: sources/bpf-next/scripts/cc-version.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/cc-version.sh`
- Purpose: identifies the active C compiler as GCC or Clang, computes canonical version, and enforces a minimum supported version.
- Important symbols: `get_c_compiler_info()` preprocesses a tiny source to inspect predefined macros; `get_canonical_version()` normalizes version tuples; final case statement chooses minimum version via `min-tool-version.sh`.
- Dependencies/integration: build-time toolchain gate used by kbuild. Supports multiword compiler commands because it preserves original `$@`.
- Risks/study notes: only GCC and Clang are recognized. Unknown compilers hard-fail even if otherwise compatible.
