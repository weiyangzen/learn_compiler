# Research: sources/bpf-next/scripts/basic/fixdep.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/basic/fixdep.c`
- Purpose: host tool that transforms compiler `.d` dependency files into kbuild `.cmd` fragments while replacing broad `autoconf.h` dependencies with fine-grained `include/config/*` symbol deps.
- Important symbols: hash tables for seen config/file items, `parse_config_file()` scanning `CONFIG_*` tokens, `parse_dep_file()` parsing make-style depfiles and emitting `savedcmd_*`, `source_*`, and `deps_*` variables.
- Dependencies/integration: integral to kbuild incremental rebuild logic; reads prereq files to grep config symbols, ignores `include/generated/autoconf.h`, and skips parsing binary Rust artifacts like `.rlib`/`.rmeta`.
- Risks/study notes: correctness relies on over-approximation, not full C parsing. It can add extra rebuild triggers from comments, which is acceptable by design. Study the output contract comments: `modpost` also parses the generated variable assignments.
