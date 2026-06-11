# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_distill.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_distill.c`
Purpose: exercises libbpf’s base/split BTF distillation and relocation logic, including anonymous type handling, duplicate-name disambiguation, missing-type failures, endianness propagation, and embedded-type size checks.

Important symbols/configuration: `test_distilled_base()` is the main coverage case; `btf__distill_base()` produces `btf3`/`btf4`; `btf__relocate()` rebinds distilled split BTF back to a full base. The `VALIDATE_RAW_BTF` blocks are the real specification: named composite/enum base types become empty shells in distilled base, anonymous ones are copied into split BTF in full.

Dependencies/integration: relies on libbpf BTF constructors/parsers plus selftest assertion macros from `test_progs.h` and `btf_helpers.h`. `test_btf_distill()` registers subtests for the selftests harness.

Risks: this test is tightly coupled to exact type ID remapping and textual raw-BTF dumps, so benign libbpf serialization changes can break it. Negative cases depend on `-EINVAL`, so error contract changes would also ripple here.

Study notes: this file is a good map of intended `btf__distill_base()` semantics: reference closure over split types, anonymous type duplication into split output, ambiguity-by-name/size rules, and relocation failure modes when target base BTF cannot uniquely satisfy a distilled placeholder.
