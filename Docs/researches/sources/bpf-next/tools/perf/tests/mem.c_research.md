# Research: sources/bpf-next/tools/perf/tests/mem.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/mem.c`
- Purpose: verifies formatting of memory data source annotations into perf’s human-readable strings.
- Key symbols: `check()` creates a `mem_info`, stores a `union perf_mem_data_src`, concatenates `perf_mem__snp_scnprintf()` and `perf_mem__lvl_scnprintf()` output, and compares against expected strings like `"N/ARemote L4 hit"`.
- Dependencies/integration: covers the `mem-events` / `mem-info` decoding path from sampled `perf_mem_data_src` bitfields to UI text.
- Risks/study notes: this is formatting coverage only; it does not validate the kernel’s encoding of `data_src`, just perf’s interpretation.
