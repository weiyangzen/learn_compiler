# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-s390.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-s390.c`
- Purpose/integration: s390 arch plug-in adds custom parsing for call targets and PC-relative load/store-like moves, plus simple cpuid parsing for arch metadata.
- Important symbols/deps: `s390_call__parse()` resolves `,addr<sym>` call syntax into `ops->target`; `s390_mov__parse()` splits `source,target` strings and captures target symbol names; `s390__associate_ins_ops()` overrides generic jump detection for `bras/brasl/basr`, `br`, and `*rl` moves; depends on annotate/data/disasm/map/symbol/thread helpers.
- Risks/study notes: instruction classification is permissive (`strchr(name, 'j')` and broad branch prefixes); `arch__new_s390()` returns `NULL` on cpuid parse failure without freeing `arch`; `s390__cpuid_parse()` only preserves `family` and drops parsed model strings.
