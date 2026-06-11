# Research: sources/bpf-next/lib/tests/module/gen_test_kallsyms.sh

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/module/gen_test_kallsyms.sh`
- Purpose: generates C modules with many exported symbols to stress/test kallsyms behavior.
- Important symbols: `gen_num_syms()`, per-module emitters `gen_template_module_data_{a,b,c,d}()`, `FIRST_B_LOOKUP`, and the `case` on derived `TEST_TYPE`.
- Dependencies/config: consumes target path, symbol count, and scale factor from kbuild; writes sources under `lib/tests/module`.
- Integration role: module `a/c/d` emit exported globals `auto_test_<prefix>_%010d`; module `b` emits an `extern` to one `a` symbol and returns it from `auto_runtime_test()`, creating a reference/lookup scenario.
- Risks/study notes: script uses unquoted shell expansions and `sed`; generation logic is simple but sensitive to path naming conventions (`test_kallsyms_<type>.c`) and numeric inputs.
