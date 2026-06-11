# Research: sources/bpf-next/scripts/checkincludes.pl

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/checkincludes.pl`
- Purpose: reports or removes duplicate `#include` directives in source files.
- Important symbols: `-r` enables in-place rewrite; otherwise it only warns. Duplicate detection is per exact include target string captured by regex.
- Dependencies/integration: standalone Perl maintenance tool over provided file paths.
- Risks/study notes: like `checkdeclares.pl`, it is macro/ifdef unaware and may produce false positives in conditional code. In remove mode it preserves only the last remaining instance as counts decrement, which is simple but not semantics-aware.
