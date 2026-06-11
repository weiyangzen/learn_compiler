# Research: sources/bpf-next/tools/testing/selftests/bpf/test_verifier.c

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_verifier.c`
- Purpose: large standalone verifier regression harness that loads synthetic BPF programs, applies map/prog/BTF fixups, checks verifier accept/reject results and logs, optionally runs loaded programs, and validates rewritten instructions.
- Important symbols/config:
  - `struct bpf_test` is the central testcase schema: instructions, fixup indices, expected/unexpected rewritten subsequences, expected verifier strings, runtime test data, BTF info, and flags.
  - Program generators/fillers: `bpf_fill_*` helpers populate large or special instruction streams.
  - Fixup infrastructure: `do_test_fixup()` creates required maps/program arrays/BTF-backed maps and patches instruction immediates/BTF IDs.
  - Log/program validation: `cmp_str_seq()`, `find_all_insn_subseqs()`, `check_xlated_program()`.
  - Privilege handling: `set_admin()`, `is_admin()`, `test_as_unpriv()`, `get_unpriv_disabled()`.
- Dependencies:
  - libbpf program/map/BTF APIs.
  - Local helpers from `autoconf_helper.h`, `unpriv_helpers.h`, `cap_helpers.h`, `bpf_rand.h`, `test_btf.h`, `testing_helpers.h`.
  - Huge testcase table from `<verifier/tests.h>`.
- Integration role: primary verifier conformance/regression binary, covering instruction validation, rewrite behavior, helper/map capability constraints, kfuncs, BTF-backed maps, and privileged/unprivileged load paths.
- Risks:
  - Very stateful and environment-sensitive: kernel config, capabilities, JIT, unprivileged sysctl, `bpf_testmod`, and supported map/prog types all affect results.
  - Uses a massive fixed log buffer and string matching heuristics; expected log strings are fragile across verifier message changes.
  - Dynamic fixup paths can skip tests silently when features are unavailable.
- Study notes:
  - `struct bpf_test` is the key to understanding the suite design.
  - `do_test_single()` is the full testcase lifecycle: fixup, load, log check, translated-insn check, test-run execution.
  - The file tests both semantic result and transformed machine-independent program form, not just accept/reject.
