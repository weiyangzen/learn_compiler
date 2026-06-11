# Research: sources/bpftrace/tests/portability_analyser.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/portability_analyser.cpp`
- Purpose: tests the portability analysis pass across a near-full semantic pipeline.
- Important symbols: pipeline includes parse, attachpoint checks, probe/AP expansion, args resolver, macro expansion, map sugar, field analysis, named params, type resolver, and finally `CreatePortabilityPass()`.
- Dependencies: multiple AST/type passes, `btf_common.h`, `mocks.h`, `parser.h`, placeholder `ast::CDefinitions`/`ast::TypeMetadata`, and `get_mock_function_info()`.
- Integration role: checks whether scripts using nonportable constructs are rejected while BTF-backed `fentry` argument access remains allowed.
- Risks/study notes: tests mostly assert pass success vs diagnostic presence, not exact messages; visible policy includes banning generic field access, positional parameters, and `curtask` under portability constraints.
